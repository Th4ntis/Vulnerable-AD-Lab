# Toggling ADCS ESC Paths

The role can stand up an **Enterprise Root CA** (`vuln-lab-CA`) and layer on the AD CS escalation paths **ESC1, ESC2, ESC3, ESC4, ESC6, ESC7, and ESC8**, each independently switchable. This page covers the master switch, every per-ESC toggle, the two hard requirements (CA on the DC, internet for module installs), and how to add or remove a path.

> **Where to set these:** all ESC variables go in the `role_vars:` block of the **CA host** in `ad-ludus/range-config.yml` (DC01 in the shipped config). They override the defaults in the role's `defaults/main.yml`.

## The master switch

```yaml
vuln_ad_enable_adcs_esc: true     # gates the entire AD CS task file
```

This gates whether the CA gets installed and any ESC runs at all. **Set it `true` on exactly one host — the CA.** In the shipped config DC01 is `true` and SRV02 is `false`. Having two CAs in one small lab only causes confusion.

## Per-ESC toggles

All default to `true`. Set any to `false` to skip just that path.

```yaml
role_vars:
  vuln_ad_enable_adcs_esc: true       # master (CA host only)

  vuln_ad_adcs_enable_esc1: true      # enrollee-supplies-subject + client-auth template
  vuln_ad_adcs_enable_esc2: true      # Any Purpose EKU template
  vuln_ad_adcs_enable_esc3: true      # Certificate Request Agent (enrollment agent) template
  vuln_ad_adcs_enable_esc4: true      # client-auth template + dangerous GenericAll ACL
  vuln_ad_adcs_enable_esc6: true      # EDITF_ATTRIBUTESUBJECTALTNAME2 on the CA (SAN injection)
  vuln_ad_adcs_enable_esc7: true      # grant ManageCA (+ManageCertificates) to a low-priv user
  vuln_ad_adcs_enable_esc8: true      # Web Enrollment HTTP endpoint (NTLM relay target)
```

| Toggle | Path | What the role does | Needs DC? | Needs internet? |
|---|---|---|---|---|
| `vuln_ad_adcs_enable_esc1` | **ESC1** | Creates `VulnESC1`: enrollee-supplies-subject + Client Authentication EKU, enrollable by `Domain Users` | ✅ | ✅ (PSGallery `ADCSTemplate`) |
| `vuln_ad_adcs_enable_esc2` | **ESC2** | Creates `VulnESC2`: Any Purpose EKU | ✅ | ✅ |
| `vuln_ad_adcs_enable_esc3` | **ESC3** | Creates `VulnESC3`: Certificate Request Agent EKU | ✅ | ✅ |
| `vuln_ad_adcs_enable_esc4` | **ESC4** | Creates `VulnESC4` and grants `GenericAll` on the template object to a low-priv principal | ✅ | ✅ |
| `vuln_ad_adcs_enable_esc6` | **ESC6** | Sets `EDITF_ATTRIBUTESUBJECTALTNAME2` on the CA (SAN injection on *any* template), restarts `certsvc` | ❌ (runs on CA host) | ❌ (`certutil`) |
| `vuln_ad_adcs_enable_esc7` | **ESC7** | Grants `ManageCA` (and optionally `ManageCertificates`) on the CA to a low-priv principal | ✅ | ✅ (PSGallery `PSPKI`) |
| `vuln_ad_adcs_enable_esc8` | **ESC8** | Installs the Web Enrollment HTTP endpoint (`http://<host>/certsrv`) as an NTLM-relay target | ❌ | ❌ |

> **Note:** there is no ESC5 in this role. ESC2/ESC3 reuse the ESC1 base template with only the EKU swapped, so they also permit an enrollee-supplied subject; the ESC4 template is likewise permissive — its intended exercise is the `GenericAll` ACL takeover, not the template content. `certipy find -vulnerable` still flags each by its distinguishing condition.

## Related tuning variables

```yaml
vuln_ad_adcs_ca_common_name: 'vuln-lab-CA'      # the CA's common name

vuln_ad_adcs_esc1_template: 'VulnESC1'          # template display names
vuln_ad_adcs_esc2_template: 'VulnESC2'
vuln_ad_adcs_esc3_template: 'VulnESC3'
vuln_ad_adcs_esc4_template: 'VulnESC4'

vuln_ad_adcs_esc1_enroll_principal: 'Domain Users'   # who may enroll ESC1-4
vuln_ad_adcs_esc4_acl_principal:    'Domain Users'   # who gets GenericAll on the ESC4 template

vuln_ad_adcs_esc7_principal: 'lolth'                 # who gets CA management rights (must exist)
vuln_ad_adcs_esc7_manage_certificates: true          # also grant ManageCertificates (CA officer)

vuln_ad_adcs_esc1_allow_fail: true                   # soft-fail if PSGallery is unreachable
```

> `vuln_ad_adcs_esc7_principal` defaults to `lolth`, which is created by the AS-REP roast section. If you disable AS-REP roasting (`vuln_ad_enable_asreproast: false`) or change that account name, point ESC7 at an account that actually exists.

## Two hard requirements

### 1. Keep the CA on the DC for the full set

ESC1–ESC4 and ESC7 write into the directory's Configuration partition (publishing templates, template ACLs, CA ACLs). That requires Enterprise Admin rights, which the role gets by running as `SYSTEM` on the **DC**. The tasks are gated so they run **only on a Domain Controller**.

- **CA on the DC** (default) → you get ESC1, ESC2, ESC3, ESC4, ESC6, ESC7, ESC8.
- **CA on a member server** → only ESC6 and ESC8 apply; ESC1–ESC4 and ESC7 are skipped, because that host's `SYSTEM` is not an Enterprise Admin. For the full set you would have to supply domain EA credentials and adapt the task.

### 2. Internet during deploy (for template/ACL ESCs)

ESC1–ESC4 install the `ADCSTemplate` PowerShell module and ESC7 installs `PSPKI`, both from the PSGallery, so **the CA host needs internet during the deploy**. Ludus VMs normally have it via the Ludus router — just don't enter `ludus testing` mode until after the first successful deploy.

`vuln_ad_adcs_esc1_allow_fail` (default `true`) controls what happens if the gallery is unreachable:

- `true` → the template/ESC7 steps are **skipped with a warning**; ESC6 and ESC8 still apply.
- `false` → a missing module **hard-fails** the deploy, so you notice immediately.

```yaml
vuln_ad_adcs_esc1_allow_fail: false   # make missing-internet a hard error instead of a warning
```

## Recipes

### Only ESC1 and ESC8 (a focused relay-to-cert lab)

```yaml
role_vars:
  vuln_ad_enable_adcs_esc: true
  vuln_ad_adcs_enable_esc1: true
  vuln_ad_adcs_enable_esc2: false
  vuln_ad_adcs_enable_esc3: false
  vuln_ad_adcs_enable_esc4: false
  vuln_ad_adcs_enable_esc6: false
  vuln_ad_adcs_enable_esc7: false
  vuln_ad_adcs_enable_esc8: true
```

### No AD CS at all

```yaml
role_vars:
  vuln_ad_enable_adcs_esc: false
```

### Air-gapped deploy (no PSGallery) — only the ESCs that need no internet

```yaml
role_vars:
  vuln_ad_enable_adcs_esc: true
  vuln_ad_adcs_enable_esc1: false
  vuln_ad_adcs_enable_esc2: false
  vuln_ad_adcs_enable_esc3: false
  vuln_ad_adcs_enable_esc4: false
  vuln_ad_adcs_enable_esc7: false
  vuln_ad_adcs_enable_esc6: true     # certutil, no internet
  vuln_ad_adcs_enable_esc8: true     # web enrollment, no internet
```

## Applying a change

```bash
ludus range config set -f range-config.yml
ludus range deploy -t user-defined-roles      # re-run roles only
```

All AD CS tasks are idempotent, so re-running is safe — an existing template or ACL is detected and left alone.

## Removing an ESC path (because toggles do not reverse)

Flipping a per-ESC toggle to `false` only stops it being re-created; it does **not** delete a template or clear an ACL already on the CA. To actually remove a path, rebuild the DC from template (cleanest):

```bash
ludus range rm -n "<range>-dc01" && ludus range deploy
```

…or undo it manually on the CA (PowerShell, as admin):

```powershell
# ESC1-4: remove a vulnerable template
Import-Module ADCSTemplate
Remove-ADCSTemplate -DisplayName 'VulnESC1'     # repeat per template; or use certtmpl.msc

# ESC6: clear the SAN-injection flag and restart the CA
certutil -setreg policy\EditFlags -EDITF_ATTRIBUTESUBJECTALTNAME2
Restart-Service certsvc

# ESC7: remove ManageCA/ManageCertificates from the principal (PSPKI)
Import-Module PSPKI
$ca = Get-CertificationAuthority
$acl = $ca | Get-CertificationAuthorityAcl
# remove the ACE for the principal, then: $acl | Set-CertificationAuthorityAcl

# ESC8: remove Web Enrollment
Uninstall-WindowsFeature ADCS-Web-Enrollment
```

## Verify the ESCs from Kali

```bash
certipy find -u arasta@spidersweb.local -p 'Backup#Admin2024' -dc-ip 10.<range>.10.10 -vulnerable -stdout
```

`certipy` labels each finding by its ESC class. The full exploitation walkthrough (ESC1 UPN abuse, ESC3 on-behalf-of, ESC4 template rewrite, ESC6 SAN injection, ESC7 flag flip, ESC8 relay + coercion) is on [[Attack Paths]].

See also: [[Range Configuration]] (CA placement) · [[Troubleshooting]] (PSGallery / CA errors).
