# Toggling Vulnerabilities

Every vulnerability class in this role is an independent **toggle**. This page explains how toggling works and lists every switch. For the AD CS certificate paths, see the dedicated page: [[Toggling ADCS ESC Paths]].

## How toggling works

1. **Defaults** live in the role's `defaults/main.yml`. Every toggle defaults to `true`, so a bare deploy gives you the full lab.
2. **Override per VM** in the `role_vars` block of that VM in `ad-ludus/range-config.yml`. A value in `role_vars` wins over the default.
3. **Scope matters.** The role auto-detects DC vs. member:
   - **DC-only** tasks (user/ACL/template changes) run **only** on the primary DC.
   - **Host-level** tasks (SMB signing, null sessions, spooler) run on **every** VM the role is applied to.
   - So some toggles only have an effect on the DC even if you set them on a member.

### Example: disable Kerberoast, keep everything else

```yaml
# DC01 role_vars:
role_vars:
  vuln_ad_enable_kerberoast: false
```

### Apply a change

```bash
ludus range config set -f range-config.yml
ludus range deploy -t user-defined-roles     # re-run roles only (fast, idempotent)
```

> ⚠️ **Toggles are apply-time, not reversible.** Setting a toggle to `false` stops that vuln being (re)created on the next run — it does **not** remove a misconfiguration already present on a host. To truly remove one, manually undo it or rebuild the VM from template (`ludus range rm -n <vm> && ludus range deploy`). See [[Deploying on Ludus]].

## Master switches

Several toggles are "master" includes — turn one off and its whole task file is skipped.

| Master toggle | Controls | Scope |
|---|---|---|
| `vuln_ad_enable_kerberoast` | Kerberoastable SPN accounts | DC |
| `vuln_ad_enable_asreproast` | AS-REP roastable accounts | DC |
| `vuln_ad_enable_password_in_description` | Passwords in `description` | DC |
| `vuln_ad_enable_ldap_null_session` | Anonymous LDAP bind | DC |
| `vuln_ad_enable_smb_null_session` | SMB null-session enumeration | Every host |
| `vuln_ad_enable_relay` | SMB/LDAP signing off + Spooler | Every host |
| `vuln_ad_enable_adcs_esc` | All AD CS ESC paths → see [[Toggling ADCS ESC Paths]] | CA host |
| `vuln_ad_enable_misc` | DCSync ACL + GPP cpassword | DC |
| `vuln_ad_enable_constrained_delegation` | KCD + protocol-transition accounts | DC |
| `vuln_ad_enable_rbcd` | Writable computer object (RBCD) | DC |

## Full vulnerability reference

| Vulnerability | Primary toggle | Scope | Key tuning vars |
|---|---|---|---|
| **Kerberoast** | `vuln_ad_enable_kerberoast` | DC | `vuln_ad_kerberoast_accounts` (name/password/spn list) |
| **AS-REP roast** | `vuln_ad_enable_asreproast` | DC | `vuln_ad_asrep_accounts` |
| **Password in description** | `vuln_ad_enable_password_in_description` | DC | `vuln_ad_description_accounts` |
| **LDAP null session** | `vuln_ad_enable_ldap_null_session` | DC | — |
| **SMB null session** | `vuln_ad_enable_smb_null_session` | Every host | — |
| **SMB signing off (relay)** | `vuln_ad_enable_relay` → `vuln_ad_relay_disable_smb_signing` | Every host | — |
| **LDAP signing off (relay)** | `vuln_ad_enable_relay` → `vuln_ad_relay_disable_ldap_signing` | DC | — |
| **Spooler / coercion** | `vuln_ad_enable_relay` → `vuln_ad_relay_enable_spooler` | Every host | — |
| **DCSync ACL** | `vuln_ad_enable_misc` → `vuln_ad_misc_enable_dcsync_acl` | DC | `vuln_ad_misc_dcsync_user` (default `lolth`) |
| **GPP cpassword** | `vuln_ad_enable_misc` → `vuln_ad_misc_enable_gpp_cpassword` | DC | `vuln_ad_misc_gpp_username` (default `anansi`) |
| **Unconstrained delegation** | set from DC | DC | `vuln_ad_unconstrained_computers: ['SRV02']` |
| **Constrained delegation (KCD)** | `vuln_ad_enable_constrained_delegation` | DC | `vuln_ad_constrained_delegation_accounts` (incl. `protocol_transition`) |
| **RBCD (writable computer)** | `vuln_ad_enable_rbcd` | DC | `vuln_ad_rbcd_writable_targets` (target/principal/right) |
| **AD CS ESC1–ESC8** | `vuln_ad_enable_adcs_esc` + per-ESC | CA | see [[Toggling ADCS ESC Paths]] |

The `relay` and `misc` masters have sub-toggles so you can keep the class on but drop one piece (e.g. keep SMB signing off but turn off the Spooler). Setting the sub-toggle to `false` under its enabled master skips just that step.

## Notable default accounts

Passwords are intentionally present in common wordlists so hashes crack fast.

| Account | Why it matters |
|---|---|
| `lolth` | AS-REP roastable **and** holds the DCSync ACL + ESC7 CA rights — the shortest path to DA |
| `arasta` | Password in `description`; holds `GenericWrite` over `SRV02$` (RBCD) |
| `svc_mordred` | Constrained delegation w/ protocol transition → `CIFS/DC01`; also kerberoastable |
| `anansi` | GPP cpassword account (`Local*8`) |
| `svc_shelob` / `svc_aragog` / `svc_ungoliant` | Kerberoastable SPN accounts |

Override any account list in `role_vars` to change names, passwords, or SPNs. All accounts/passwords/SPNs live in `defaults/main.yml`.

Next: [[Toggling ADCS ESC Paths]] · [[Attack Paths]] · [[Verifying the Lab]].
