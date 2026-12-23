# Service and DMZ VLANs

Set up by hand on 2026-10-27, tests corrected on 2026-11-03.

Lab guests are split by exposure: internal services in one VLAN, anything reachable from the
internet in another. The hypervisor's management address stays outside both.

| Network | VLAN | Subnet | Gateway | Purpose |
|---|---|---|---|---|
| LAB | untagged | `10.30.0.0/24` | `10.30.0.1` | management: the Proxmox host itself |
| LAB_SERVICES | 33 | `10.30.3.0/24` | `10.30.3.1` | internal services (Gitea, reverse proxy) |
| LAB_DMZ | 34 | `10.30.4.0/24` | `10.30.4.1` | services exposed to the internet |

Numbering rule: VLAN ID = 30 + third octet. DHCP serves `.100–.199`, everything below is static.

## Router (OPNsense)

1. **Interfaces → Devices → VLAN**: one device per tag, parent = the physical port that leads
   to the Proxmox host. The VLAN goes on the port, not on the LAB interface.
2. **Interfaces → Assignments**: assign each device, enable it, set the static gateway address.
3. DHCP range for each network.
4. Firewall, the same policy in both VLANs:
   - DNS to the router is allowed,
   - everything else on the router is blocked,
   - every internal network is blocked, the other lab VLAN included,
   - the internet is allowed.

   The DMZ gets no exceptions to this policy. Access *into* LAB_SERVICES is opened per service.

Internal networks are one alias with the whole lab as `10.30.0.0/16`, so a new lab VLAN is
blocked by default.

## Hypervisor (Proxmox)

`vmbr0` is VLAN aware. The guest's network card carries the tag, the guest knows nothing about it:

```
net0: ...,bridge=vmbr0,tag=33
```

A card **without** a tag lands in the management network, and nothing warns about it. That is why
the VM template has no network card at all (see [02-guest-templates.md](02-guest-templates.md)).

## Verification

Run from a guest inside the VLAN. Pinging from the router's own diagnostics page bypasses the
rules and proves nothing.

| Test | Expected |
|---|---|
| `ip -4 addr`, `ip route` | address from the VLAN, default route through its gateway |
| `apt update` | works: DNS and internet |
| `curl -m 5 -k https://<vlan-gateway>` | timeout |
| `nc -zv -w 3 <host-in-the-other-vlan> 22` | timeout, in both directions |
| `nc -zv -w 3 10.30.0.10 8006` | timeout |

## Lessons learned

- **Test against a host in the other network, not its gateway.** The first round only targeted
  gateways, which a separate rule blocks, so it missed that the alias did not cover the new VLANs.
- **In OPNsense, aliases have their own Apply.** Applying firewall rules does not reload alias
  contents. `pfctl -t <ALIAS> -T show` prints what is really loaded.
- **Changing the tag on a running guest** switches the network at once, but the old address stays
  until the lease is renewed. Restart the guest.
