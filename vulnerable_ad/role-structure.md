---
title: ludus_vulnerable_ad - Role Structure
tags:
  - ludus
  - active-directory
  - ansible
  - vulnerable-ad
  - homelab
domain: spidersweb.local
created: 2026-12-08
---

# ludus_vulnerable_ad - Role Structure

How this repo is laid out, which parts are the **Ansible role** vs. the **Ludus/lab scaffolding**, and which files actually run commands on the hosts to make them vulnerable.

> [!info] Lab facts
> - **Domain:** `spidersweb.local` (NetBIOS `SPIDERSWEB`)
> - **Hosts:** `DC01` (primary DC + ADCS CA), `SRV02` (member / relay + unconstrained delegation), `kali` (attacker, not domain-joined)

## What is the Ansible role?

The role is everything that follows the standard Ansible role directory layout. Ansible auto-loads `main.yml` from `defaults/`, `meta/`, and `tasks/`; `tasks/main.yml` then pulls in the rest.

```
vulnerable_ad/
├── defaults/main.yml      # role default variables (vuln toggles, account lists)
├── meta/main.yml          # role metadata (name, dependencies, galaxy info)
├── tasks/                 # the actual work the role performs
│   ├── main.yml           #   entry point - includes the task files below
│   ├── kerberoast.yml
│   ├── asreproast.yml
│   ├── password_in_description.yml
│   ├── ldap_null_session.yml
│   ├── smb_null_session.yml
│   ├── relay.yml
│   ├── adcs_esc.yml
│   └── misc_dc.yml
└── files/                 # static files the tasks copy to the targets
    ├── esc1_template.json
    ├── esc2_template.json
    └── esc3_template.json
```

### Not part of the role (lab scaffolding + docs)

- `range-config.yml` - the **Ludus range config**. It defines which VMs to build and *applies* the role to them (`roles: [vulnerable_ad]`). It lives beside the role, not inside it.
- `README.md` - project docs
- `attack-path.md` - the attack walkthrough / usage guide

When `ludus ansible roles list` shows this role, it's the `defaults/ + meta/ + tasks/ + files/` tree that got installed. `range-config.yml`, `README.md`, and `attack-path.md` stay on your side as config and reference.

## Which files run the commands on the hosts?

The files in `tasks/` are the ones that actually do the work. Each (except `main.yml`) uses `ansible.windows.win_powershell` to execute PowerShell on the target that **creates the vulnerable object or flips the vulnerable setting**.

### `tasks/main.yml` is the orchestrator

It doesn't make anything vulnerable itself. It:

1. Detects whether the host is a DC or a member server (and reads domain info).
2. Then conditionally `include_tasks:` each of the other task files, gated by:
   - the **toggle** from `defaults/main.yml` (e.g. `vuln_ad_enable_kerberoast`), and
   - **where it's allowed to run** (`vuln_ad_is_dc` for AD-object tasks; host-level tasks like SMB/relay run on every host the role is applied to).

### The task files that make hosts vulnerable

| File | What it does on the host | Scope |
|------|--------------------------|-------|
| `tasks/main.yml` | Decides **what runs where** (no vuln actions itself) | - |
| `tasks/kerberoast.yml` | Creates SPN service accounts (`New-ADUser` + `Set-ADUser -ServicePrincipalNames`) | DC only |
| `tasks/asreproast.yml` | Creates accounts with Kerberos pre-auth disabled | DC only |
| `tasks/password_in_description.yml` | Creates users with passwords in the `description` field | DC only |
| `tasks/ldap_null_session.yml` | Enables anonymous LDAP bind | DC only |
| `tasks/smb_null_session.yml` | Enables SMB null sessions | Every host |
| `tasks/relay.yml` | Disables SMB/LDAP signing, enables Spooler | Every host |
| `tasks/adcs_esc.yml` | Sets up the ADCS ESC1-8 misconfigurations | CA host |
| `tasks/misc_dc.yml` | DCSync ACL, GPP cpassword in SYSVOL, unconstrained delegation | DC only |

### Supporting pieces

- `files/*.json` - static ADCS certificate-template definitions that `adcs_esc.yml` imports.
- `defaults/main.yml` - supplies the data (names, passwords, toggles) those tasks consume.

> [!example] How a task runs (kerberoast)
> `tasks/kerberoast.yml` loops over `vuln_ad_kerberoast_accounts` from `defaults/main.yml` and, for each entry, runs PowerShell that calls `New-ADUser` then adds the SPN with `Set-ADUser -ServicePrincipalNames` - the SPN is what makes the account roastable.

## The division in one line

- **`tasks/main.yml`** = decides *what runs where*.
- **`tasks/*.yml` (the rest)** = actually *run the commands* that make the host vulnerable.
- **`defaults/main.yml`** = the *data and toggles* feeding them.
- **`files/*.json`** = *static assets* the tasks import.

## Related

- [[attack-path]]
