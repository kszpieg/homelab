# homelab — Andúril

*Narsil was broken; Andúril was reforged from its shards. My notes are the shards —
this repository is the blade: a homelab that can be rebuilt from code.*

Infrastructure as code for my homelab: Proxmox, networking and self-hosted services,
rebuilt from code rather than by hand.

> The forge is Gitea on my own hardware. GitHub holds a read-only push mirror —
> changes made on GitHub are overwritten, and GitHub Actions stay disabled
> (workflows target the homelab's own runners).

## What's running

| Host | Runs on | Role |
|---|---|---|
| `gandalf` | dedicated appliance | OPNsense: routing, firewall, DNS |
| `manwe` | Intel NUC | Proxmox VE, hosts all lab guests |
| `celebrimbor` | LXC on `manwe` | Gitea, the home of this repository |
| `gwaihir` | [Mikrus](https://mikr.us) 2.1 VPS, outside the house | WireGuard hub, ntfy notifications |

Hosts are named after Tolkien characters, matched to what they do: Celebrimbor was a smith,
so he runs the forge.

## Repository layout

| Path | Contents |
|---|---|
| `hosts/<host>/<service>/` | configuration files as they are deployed on each host |
| `docs/manual/` | how each piece was first set up by hand — the specification for the code |

## Secrets

Secrets live in this repository, encrypted with [SOPS](https://getsops.io/) and
[age](https://github.com/FiloSottile/age).

- Files with secrets are named `*.enc.*`. Names and structure stay readable; values are
  encrypted.
- In application configs only the secret values are encrypted, so changes to everything else
  show up in a normal diff. The rules are in [`.sops.yaml`](.sops.yaml).
- Every file has two recipients: a workstation key and a recovery key that is stored on no machine.
- A [gitleaks](https://github.com/gitleaks/gitleaks) pre-commit hook blocks plaintext secrets
  before they reach the history.

## Status

Every service goes through the same loop: set it up by hand, write down what was done,
then tear it down and rebuild it from code.

- [x] VLANs for services and a DMZ
- [x] Guest templates: Debian 13 for LXC and VMs (cloud-init)
- [x] Gitea with a push mirror to GitHub, including a tested restore from backup
- [ ] Reverse proxy with wildcard certificates
- [ ] Blog served from the lab, with a failover copy outside the house
- [ ] Rebuild everything above with OpenTofu and Ansible

## License

[MIT](LICENSE)
