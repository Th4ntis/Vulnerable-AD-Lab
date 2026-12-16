# ad-ludus

**Ludus** deployment of the `vulnerable_ad` lab: a primary DC + CA, a member
server, and a Kali attacker, with the AD misconfigurations applied automatically.

```
ad-ludus/
└── range-config.yml   # DC01 + SRV02 + kali; applies vulnerable_ad to the targets
```

> [!note] Single canonical role
> The role is not copied in here. It lives once at `../vulnerable_ad` (shared with
> `ad-standalone/`); you register that folder with Ludus (see Deploy).

> [!note] Why this is different from ad-standalone
> Ludus provisions the VMs, builds the domain (`domain:` blocks), and runs Ansible
> for you, so there is no inventory or domain-build playbook here. For
> Proxmox/QEMU/VMware, use `ad-standalone/` instead.

## Prerequisites

- A working Ludus server (`ludus` CLI configured against it).
- Windows Server + Kali templates available (`ludus templates list`).

## Deploy

```bash
# 1. Register the canonical role with Ludus (registers as `vulnerable_ad`)
ludus ansible role add -d ../vulnerable_ad
ludus ansible roles list            # confirm `vulnerable_ad` is listed

# 2. Apply the range config and deploy
ludus range config set -f range-config.yml
ludus range deploy
```

Deploy with internet reachable (do not enter `ludus testing` mode before the first
deploy) so the ADCS ESC steps can pull the `ADCSTemplate` / `PSPKI` PowerShell
modules.

## The range at a glance

| VM | Role in the lab | vulnerable_ad applied |
|---|---|---|
| **DC01** | primary DC + Enterprise CA; all domain + all ADCS ESC vulns | yes (`vuln_ad_enable_adcs_esc: true`) |
| **SRV02** | member server: relay target + unconstrained-delegation box | yes (host-level vulns; no CA) |
| **kali** | attacker, not domain-joined | no (plain box; tooling is the Kali-Lab's job) |

## Customise

- **VM sizing / template / IP:** edit each VM block (`template`, `ram_gb`, `cpus`,
  `vlan`, `ip_last_octet`).
- **Which vulns:** toggle `vuln_ad_enable_*` under a target's `role_vars` (defaults
  live in `../vulnerable_ad/defaults/main.yml`).
- **Role name mismatch:** if `ludus ansible roles list` shows a different name, change
  the `roles:` entries to match it.

## What the role does

See `../vulnerable_ad/README.md` and `../vulnerable_ad/wiki/` for the full set of
misconfigurations (Kerberoast, AS-REP, ADCS ESC1-8, RBCD, constrained delegation,
DCSync ACL, GPP cpassword, SMB/LDAP null sessions, relay/signing, and more).
