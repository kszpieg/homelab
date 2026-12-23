# Gitea

Set up by hand between 2026-11-19 and 2026-12-23. Host: `celebrimbor`.

Gitea runs from the official binary as a systemd service, with SQLite and the system's OpenSSH.

## Container

Unprivileged LXC from `debian-13-standard`:

```
cores: 2
features: nesting=1
hostname: celebrimbor
memory: 1024
nameserver: 10.30.3.1
net0: name=eth0,bridge=vmbr0,firewall=1,gw=10.30.3.1,ip=10.30.3.30/24,tag=33,type=veth
onboot: 1
rootfs: local-lvm:vm-100-disk-0,size=50G
searchdomain: spylabs.dev
swap: 512
unprivileged: 1
```

## Base system

- Admin user in `sudo`, with a password that is unique to this host.
- `/etc/ssh/sshd_config.d/10-hardening.conf`:

  ```
  PermitRootLogin no
  PasswordAuthentication no
  KbdInteractiveAuthentication no
  AuthenticationMethods publickey
  AllowUsers ks git
  AllowAgentForwarding no
  X11Forwarding no
  MaxAuthTries 3
  LoginGraceTime 30

  Match User git
      PermitTTY no
      AllowTcpForwarding no
      AllowStreamLocalForwarding no
      AllowAgentForwarding no
      X11Forwarding no
  ```

  No `ForceCommand` for `git`: it would override the `command=` that Gitea writes per key.
- `unattended-upgrades`, and `needrestart` set to restart services automatically
  (`$nrconf{restart} = 'a';` in `/etc/needrestart/conf.d/10-restart-mode.conf`).
- `postfix` purged, `LANG=C.UTF-8`, time zone set.

## Installation

1. Download the binary and its `.asc` signature from <https://dl.gitea.com/gitea/>, then verify:

   ```bash
   gpg --keyserver hkps://keys.openpgp.org --recv 7C9E68152594688862D62AF62D9AE806EC1592E2
   gpg --verify gitea.asc gitea
   ```

2. Service account and directories:

   ```bash
   sudo adduser --system --shell /bin/bash --gecos 'Git Version Control' \
     --group --disabled-password --home /home/git git
   sudo install -d -o git -g git -m 700 /home/git/.ssh
   sudo install -d -o git -g git -m 750 /var/lib/gitea /var/lib/gitea/{custom,data,log}
   sudo install -d -o root -g git -m 770 /etc/gitea
   sudo install -o root -g root -m 755 gitea /usr/local/bin/gitea
   ```

   The binary belongs to `root`, so a compromised `git` process cannot replace it.
3. `/etc/systemd/system/gitea.service`: the
   [upstream unit](https://github.com/go-gitea/gitea/blob/v28.4.0/contrib/service/systemd/gitea.service)
   plus limits and sandboxing:

   ```ini
   MemoryHigh=640M
   MemoryMax=768M
   NoNewPrivileges=yes
   ProtectSystem=strict
   ProtectHome=read-only
   PrivateTmp=yes
   ReadWritePaths=/var/lib/gitea /home/git/.ssh
   ```

   During the web installer only, `ReadWritePaths` also needs `/etc/gitea`.
4. Run the web installer through an SSH tunnel, so it is never exposed on the network:

   ```bash
   ssh -N -L 3456:localhost:3000 ks@10.30.3.30
   ```

5. Lock the configuration down, and remove `/etc/gitea` from `ReadWritePaths`:

   ```bash
   sudo chown root:git /etc/gitea/app.ini
   sudo chmod 640 /etc/gitea/app.ini
   sudo chmod 750 /etc/gitea
   ```

## Configuration

The deployed file is [`app.enc.ini`](../../hosts/celebrimbor/gitea/app.enc.ini), with secret values
encrypted. Key choices:

- registration disabled, sign-in required to view anything,
- a separate admin account; the everyday account has no admin rights,
- system `sshd` on port 22 instead of Gitea's built-in SSH server.

**Set `SECRET_KEY` yourself.** The 28.4.0 installer does not write one, and Gitea then silently
falls back to a constant from its public source code. This key encrypts 2FA and Actions secrets
in the database. Generate it before enabling either, because changing it later makes the
existing data unreadable:

```bash
gitea generate secret SECRET_KEY
```

## Push mirror to GitHub

- The GitHub repository is created **empty**, with Actions disabled before the first sync.
- The object format must be `sha1`; GitHub does not support SHA-256 repositories.
- Token: fine-grained, this repository only, Contents and Workflows read/write.
- The mirror force-pushes. Anything committed on GitHub disappears.

## Backup, upgrade and restore

Take a backup before every upgrade: a newer version may migrate the database on first start, and
the only way back is to restore.

1. Download and verify the new binary while Gitea is still running.
2. Stop Gitea and dump everything as `git`. The archive contains `app.ini` in plaintext, so keep
   it in a directory only `git` can read, outside `/var/lib/gitea/data` (the dump packs that
   whole directory, older archives included):

   ```bash
   sudo install -d -o git -g git -m 700 /var/backups/gitea
   sudo systemctl stop gitea
   sudo -H -u git GITEA_WORK_DIR=/var/lib/gitea /usr/local/bin/gitea dump \
     -c /etc/gitea/app.ini --file /var/backups/gitea/gitea-<version>.zip
   sudo unzip -tq /var/backups/gitea/gitea-<version>.zip
   ```

3. Replace the binary with `sudo install -o root -g root -m 755`, start Gitea and check the log.

**Test the restore** by running the archive as a second instance next to the real one: unpack it,
move `repos/` to `data/gitea-repositories/`, point every path in its `app.ini` to the new
directory, then set:

```ini
[server]
HTTP_ADDR = 127.0.0.1
HTTP_PORT = 3001
ROOT_URL = http://localhost:3001/
SSH_CREATE_AUTHORIZED_KEYS_FILE = false

[mirror]
ENABLED = false
```

The last two settings protect the real instance. When Gitea starts with a different `app.ini`
than before, it rewrites `~git/.ssh/authorized_keys` to use that file, so pushes would land in
the copy. An active mirror could overwrite GitHub with old state.

The restore works if signing in and cloning a repository from port 3001 both succeed.

## Verification

| Test | Expected |
|---|---|
| `systemctl is-active gitea` | `active` |
| `curl -s -o /dev/null -w '%{http_code}' http://<host>:3000/user/login` | `200` |
| `ssh -T git@<host>` | greeting with the account name, no shell |
| `sudo sshd -T -C user=git,host=x,addr=<client-ip> \| grep permittty` | `no` |
| `sudo grep -c '^SECRET_KEY' /etc/gitea/app.ini` | `1` |
| push to `main` | the same commit appears on GitHub |

## Lessons learned

- **`curl -I` returns `405`** while the installer is active: it accepts only GET and POST.
- **`.dev` is on the HSTS preload list.** Browsers force HTTPS on the hostname, so until there is
  a reverse proxy with a certificate, plain HTTP works only by IP address. `curl` and `git` are
  not affected.
- **sshd is socket-activated** in this template: `Port` in `sshd_config` does nothing, the port
  is set in `ssh.socket`.
