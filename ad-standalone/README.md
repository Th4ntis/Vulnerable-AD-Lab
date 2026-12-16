---
tags: [ansible, activedirectory, proxmox, qemu, vmware, lab]
---

# ad-standalone

Builds the `vulnerable_ad` lab on **Proxmox, QEMU/KVM, or VMware** without Ludus.
It does the three things Ludus did for you: builds the domain, applies the role,
and provides the inventory/connection config. One playbook; only the inventory you
pass with `-i` changes between platforms.

```
ad-standalone/
├── ansible.cfg            # roles_path=.. -> finds the shared ../vulnerable_ad role
├── requirements.yml       # ansible.windows, community.windows, microsoft.ad
├── site.yml               # 10-domain then 20-vulns
├── plays/
│   ├── 10-domain.yml      # promote DC01 + join SRV02 (Ludus's domain: block)
│   └── 20-vulns.yml       # apply vulnerable_ad (+ the Enterprise CA)
└── inventory/
    ├── proxmox.ini
    ├── qemu.ini
    ├── vmware.ini
    └── group_vars/
        ├── all.yml        # domain name, IPs, passwords (EDIT THESE)
        └── windows.yml    # WinRM connection settings
```

> [!note] Single canonical role / not for Ludus
> The role is not copied in here - it lives once at `../vulnerable_ad`, found via
> `roles_path=..`. Ludus runs Ansible itself and builds the domain for you, so it
> does not use this project; for Ludus use `../ad-ludus/`.

## What you provide (out of scope here)

This project installs onto **existing** VMs. Build them first:

- 2x Windows Server (2019/2022) with **WinRM enabled** - one becomes DC01, one SRV02.
- On **QEMU** use bridged/TAP networking (the DC and member must reach each other).
- Provisioning per platform (Terraform/Packer/manual/govc) is up to you; the only
  handoff this project needs is the VM IPs in the matching inventory file.

## Prerequisites (control node)

```bash
ansible-galaxy collection install -r requirements.yml
pip install "pywinrm>=0.4.3"
```

## Configure

1. Edit the inventory for your platform (`inventory/proxmox.ini`, `qemu.ini`, or
   `vmware.ini`): set `ansible_host` for `dc01` and `srv02`.
2. Edit `inventory/group_vars/all.yml`: set `dc_ip` to match your DC's IP and
   **change every password**.
3. Check `inventory/group_vars/windows.yml`: default is WinRM/HTTP 5985 + NTLM;
   switch to 5986/HTTPS if your template requires it.

## Run

```bash
cd ad-standalone
ansible-playbook site.yml -i inventory/proxmox.ini      # or qemu.ini / vmware.ini
```

Stages can run individually (see the header of `site.yml`).

## How it maps to Ludus / ad-ludus

| Ludus `range-config.yml`            | Here                                   |
|-------------------------------------|----------------------------------------|
| VM provisioning / `template:`       | you build the VMs (not included)       |
| `domain: { role: primary-dc }`      | `plays/10-domain.yml` (promote DC)     |
| `domain: { role: member }`          | `plays/10-domain.yml` (join SRV02)     |
| `roles: [vulnerable_ad]` + role_vars| `plays/20-vulns.yml`                   |
| inventory Ludus generated           | `inventory/*.ini` + `group_vars/`      |

## Notes / gotchas

- **Domain Admin is required.** The CA config in the role's `adcs_esc.yml` runs as
  `SYSTEM` via `runas` and relies on the DC's SYSTEM being an Enterprise Admin, so
  keep the CA on the DC (the default). Moving it to a member needs explicit EA creds.
- **Credential flow:** `10-domain.yml` authenticates as the local admin (no domain
  yet), then as `DOMAIN\Administrator`. For a new forest those share one password.
- **Internet during deploy:** the ADCS ESC1 step pulls PowerShell modules from
  PSGallery (it tolerates failure if offline).
- **Role not found?** Run from inside `ad-standalone/` so `roles_path=..` resolves to
  `../vulnerable_ad`.

## What the role does

See `../vulnerable_ad/README.md` and `../vulnerable_ad/wiki/` for the full set of
misconfigurations.
