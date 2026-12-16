---
tags: [ad, lab, ludus, deploy]
---

# Deploy the vulnerable_ad lab on Ludus

Ludus does the heavy lifting: it provisions the VMs, builds the domain, and runs the
role for you. You only install the role and point your range at the shipped config.

Uses: `../ad-ludus/`.

---

## Prerequisites

- A working Ludus server, with the `ludus` CLI configured against it (`ludus version`
  works).
- Templates built on the Ludus server (check `ludus templates list`):
  - a Windows Server 2019/2022 template (used for DC01 and SRV02),
  - a Kali template (for the attacker box).
- Internet reachable during the first deploy (the ADCS ESC step pulls PowerShell
  modules from PSGallery).

---

## Step 1 - Install the role on the Ludus server

From the repo (the role is at `AD-Lab/vulnerable_ad`):

```bash
ludus ansible roles add -d /path/to/AD-Lab/vulnerable_ad
ludus ansible roles list          # confirm it registered as `vulnerable_ad`
```

If it registered under a different name, you will adjust the `roles:` entries in the
range config in Step 2.

---

## Step 2 - Load the range config

The config is in `AD-Lab/ad-ludus/range-config.yml` (DC01 + SRV02 + kali).

```bash
cd AD-Lab/ad-ludus

# optional: back up whatever is in your range now
ludus range config get > my-previous-config.yml

ludus range config set -f range-config.yml
```

Before (or instead of) applying it, open `range-config.yml` and check:

1. **`template:`** values match `ludus templates list`.
2. **`roles: [vulnerable_ad]`** matches the name from Step 1.
3. IPs / VLAN / sizing suit your environment (defaults: DC `.10`, SRV02 `.11`, kali `.99`).

---

## Step 3 - Deploy

```bash
ludus range deploy
ludus range logs -f          # watch it build
```

Ludus will: clone the VMs, configure networking, promote DC01 and join SRV02 to
`spidersweb.local`, then apply `vulnerable_ad` to DC01 and SRV02. The kali box comes
up as a plain attacker (no tooling role).

To re-apply only the role later (after changing a toggle, without rebuilding VMs):

```bash
ludus ansible roles add -d /path/to/AD-Lab/vulnerable_ad   # push the new version
ludus range deploy -t user-defined-roles                   # roles only
```

---

> Note your **range number** - it becomes the second octet of every IP. With range
> number `2`, DC01 is `10.2.10.10`, SRV02 `10.2.10.11`, kali `10.2.10.99`
> (`ludus range list`).

---

## Step 4 - Connect and verify

Ludus gives each user a WireGuard VPN into their range:

```bash
ludus user wireguard > ludus.conf    # your VPN config
# import ludus.conf into WireGuard and bring the tunnel up
ludus range access                   # how to reach each VM (RDP/console creds)
```

With the tunnel up, reach the VMs on their `10.<range>.10.x` addresses. Confirm the
vulnerabilities took using the checks in `../vulnerable_ad/wiki/Verifying-the-Lab.md`,
then start attacking from Kali: `../vulnerable_ad/wiki/Attack-Paths.md`.

---

## Lifecycle

**Re-deploy after changing a toggle** (no rebuild needed; the role is idempotent):

```bash
ludus ansible roles add -d /path/to/AD-Lab/vulnerable_ad   # push the new version
ludus range config set -f range-config.yml                 # if you edited the config
ludus range deploy -t user-defined-roles                   # re-run ONLY the roles stage
```

> This role only **adds** misconfigurations; it never reverses them. Flipping a toggle
> to `false` stops it being re-applied but does not undo what is already on the host. To
> truly remove one, undo it manually or rebuild the VM.

**Snapshot for sealed testing** (after the first successful deploy):

```bash
ludus testing start      # snapshot all VMs + block internet
# ... run your attacks ...
ludus testing stop       # revert to snapshot + restore internet
```

**Tear down / reset** (rebuild from template, since the role does not self-revert):

```bash
ludus range rm -n "<range>-dc01"   # rebuild one VM; then: ludus range deploy
ludus range rm --all               # or wipe the whole range
```

---

## Toggling what gets built

Set `vuln_ad_enable_*` under a VM's `role_vars:` in `range-config.yml` (defaults are in
`../vulnerable_ad/defaults/main.yml`). See
`../vulnerable_ad/wiki/Toggling-Vulnerabilities.md` and
`../vulnerable_ad/wiki/Toggling-ADCS-ESC-Paths.md`.

## Troubleshooting

See `../vulnerable_ad/wiki/Troubleshooting.md`. Most common: the `roles:` name not
matching `ludus ansible roles list` ("role not found").
