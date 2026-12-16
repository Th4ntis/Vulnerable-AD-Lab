# ludus_vulnerable_ad

An Ansible role for **[Ludus](https://docs.ludus.cloud)** that deliberately introduces
common Active Directory misconfigurations onto Windows Server VMs so you can practice
attacking them. Built for an **isolated lab / cyber range only**.

> ⚠️ **Do not run this on any production, corporate, or internet-reachable
> machine.** It disables SMB/LDAP signing, enables null sessions, plants
> crackable credentials, and makes a CA exploitable. Only use it in a Ludus
> range you own and have authorization to test.

## Documentation

Step-by-step guides live in the repository **[Wiki](https://github.com/th4ntis/ludus_vulnerable_ad/wiki)**
(adjust the URL if your repo path differs):

- **Deploying on Ludus** — build the range and deploy, start to finish
- **Range Configuration** — the shipped `range-config.yml` explained
- **Toggling Vulnerabilities** / **Toggling ADCS ESC Paths** — turn each path on/off
- **Attack Paths** — the anonymous-recon → Domain Admin walkthrough
- **Verifying the Lab** / **Troubleshooting**

## What it creates

| Vulnerability | Where it runs | Toggle |
|---|---|---|
| **ADCS ESC1** (enrollee-supplies-subject + client-auth template for Domain Users) | CA host (DC) | `vuln_ad_adcs_enable_esc1` |
| **ADCS ESC2** (Any Purpose EKU template, enrollable by Domain Users) | CA host (DC) | `vuln_ad_adcs_enable_esc2` |
| **ADCS ESC3** (Certificate Request Agent / enrollment-agent EKU template) | CA host (DC) | `vuln_ad_adcs_enable_esc3` |
| **ADCS ESC4** (template with a dangerous `GenericAll` ACL for a low-priv principal) | CA host (DC) | `vuln_ad_adcs_enable_esc4` |
| **ADCS ESC6** (`EDITF_ATTRIBUTESUBJECTALTNAME2` – SAN injection on any template) | CA host | `vuln_ad_adcs_enable_esc6` |
| **ADCS ESC7** (`ManageCA` + `ManageCertificates` granted to a low-priv principal) | CA host (DC) | `vuln_ad_adcs_enable_esc7` |
| **ADCS ESC8** (Web Enrollment HTTP endpoint for NTLM relay to CA) | CA host | `vuln_ad_adcs_enable_esc8` |
| **NTLM relay** (SMB signing off, server + client) | member hosts (not DC) ¹ | `vuln_ad_relay_disable_smb_signing` |
| **LDAP relay** (LDAP signing not required, channel binding off) | DC | `vuln_ad_relay_disable_ldap_signing` |
| **Coercion** (Print Spooler on → PrinterBug / SpoolSample) | every host | `vuln_ad_relay_enable_spooler` |
| **Kerberoastable accounts** (SPN + weak password) | DC | `vuln_ad_enable_kerberoast` |
| **AS-REP roastable accounts** (pre-auth disabled) | DC | `vuln_ad_enable_asreproast` |
| **Password in description** | DC | `vuln_ad_enable_password_in_description` |
| **LDAP null-session / anonymous bind** | DC | `vuln_ad_enable_ldap_null_session` |
| **SMB null-session enumeration** | every host | `vuln_ad_enable_smb_null_session` |
| **DCSync ACL** (replication rights to a low-priv user) | DC | `vuln_ad_misc_enable_dcsync_acl` |
| **GPP cpassword** (`Groups.xml` in SYSVOL, decrypts to `Local*8`) | DC | `vuln_ad_misc_enable_gpp_cpassword` |
| **Unconstrained delegation** (on a member's computer account) | DC (names members) | `vuln_ad_unconstrained_computers` |
| **Constrained delegation** (KCD + protocol transition / S4U abuse) | DC | `vuln_ad_enable_constrained_delegation` |
| **RBCD** (writable computer object → `msDS-AllowedToActOnBehalfOfOtherIdentity`) | DC (names members) | `vuln_ad_enable_rbcd` |

¹ SMB-signing changes apply to **non-DC** hosts only: a DC re-enforces required SMB
signing through the Default Domain Controllers GPO (and restarting its Server service
is unsafe), so the member server is the NTLM-relay target in this lab. SMB null-session
and the Print Spooler coercion still run on every host, including the DC.

AD-object changes (users, ACLs, templates, SYSVOL) are automatically gated to run
**only on a Domain Controller**. Host-level changes run on the VMs the role is applied
to — so you make up to 3 servers vulnerable simply by adding the role to each VM in the
range. All tasks are idempotent and safe to re-run.

## Install the role on your Ludus server

```bash
# copy the role to the Ludus host, then:
ludus ansible roles add -d /path/to/ludus_vulnerable_ad
# verify
ludus ansible roles list
```

(Or add a `git+https://…` / Galaxy entry to your Ludus `requirements.yml` and
`ludus ansible roles add -r requirements.yml`.)

## Use it in a range config

A ready-to-use config ships with the role: **[`range-config.yml`](range-config.yml)** —
**2 targets + 1 attacker** (the most consolidated setup that still covers every
technique):

- **DC01** — primary DC **and** CA; holds every domain-level vuln (kerberoast, AS-REP,
  password-in-description, LDAP null session, DCSync ACL, GPP cpassword) and all ADCS
  ESCs (`vuln_ad_enable_adcs_esc: true`), plus the host-level SMB vulns.
- **SRV02** — domain member; the NTLM-relay target (SMB signing off) and the
  unconstrained-delegation box (named in DC01's `vuln_ad_unconstrained_computers`).
- **kali** — attacker; same VLAN, **not** domain-joined, **no** vuln role — the box you
  attack *from*.

Confirm template names with `ludus templates list` and the role name with
`ludus ansible roles list` (change `vulnerable_ad` → `ludus_vulnerable_ad` in
`range-config.yml` if that is how it registered). An optional
`badsectorlabs.ludus_commando` tooling role is left commented in the config; otherwise
`pipx install` nxc / certipy / impacket / bloodhound-python on the box yourself.

Then deploy as usual:

```bash
ludus range config set -f range-config.yml
ludus range deploy
```

> **ADCS note:** keep `vuln_ad_enable_adcs_esc: true` on **one** host only (the CA).
> The ESC1 step installs the `ADCSTemplate` PowerShell module from the PSGallery, so
> that host needs internet during deploy (Ludus VMs normally do via the Ludus router).
> If it can't reach the gallery, template creation (ESC1–ESC4) is skipped with a
> warning and ESC6/ESC8 still apply — set `vuln_ad_adcs_esc1_allow_fail: false` to
> make it hard-fail instead.
>
> ESC1–ESC4 are created on the **DC** (they need the AD CS module + directory writes),
> so keep the CA on the DC if you want them. ESC2/ESC3 reuse the ESC1 base template
> with only the EKU swapped, so they also permit an enrollee-supplied subject; the
> ESC4 template is likewise permissive — its intended exercise is the `GenericAll`
> ACL takeover, not the template content. `certipy find -vulnerable` will flag each by
> its distinguishing condition.

## Tuning

All accounts, passwords, SPNs and toggles live in [`defaults/main.yml`](defaults/main.yml).
Override any of them in `role_vars` per VM. The default passwords are intentionally
present in common wordlists (rockyou-adjacent) so Kerberoast/AS-REP hashes crack quickly.

## Verify (from a Kali/attacker VM in the range)

```bash
# SMB null session
nxc smb 10.x.x.0/24 -u '' -p '' --users --shares
# LDAP null session / anonymous bind
ldapsearch -x -H ldap://DC01 -b "dc=spidersweb,dc=local" "(objectclass=user)"
# Kerberoast / AS-REP
nxc ldap DC01 -u user -p pass --kerberoasting kerb.txt
nxc ldap DC01 -u '' -p '' --asreproast asrep.txt
# Password in description
nxc ldap DC01 -u user -p pass -M get-desc-users
# SMB signing (relay candidates)
nxc smb 10.x.x.0/24 --gen-relay-list targets.txt
# ADCS ESC enumeration
certipy find -u user@spidersweb.local -p pass -dc-ip 10.x.x.10 -vulnerable -stdout
# GPP cpassword
nxc smb DC01 -u user -p pass -M gpp_password
```

## Tearing it down

This role only *adds* misconfigurations; it does not remove them. To get a clean
state, redeploy the VM from the Ludus template (`ludus range rm` / re-deploy) rather
than trying to reverse individual changes.

---

## AI Assistance Disclaimer

Some of this project was developed with the assistance of **Claude Code**. AI was used to help write, structure, and refine documentation and configuration for the Vulnerable AD Ludus lab.

All AI-generated content was reviewed, tested, and validated by a human before inclusion. Any errors are my own.
