# Troubleshooting

Common issues deploying and running `ludus_vulnerable_ad`, with fixes.

## "role not found" during deploy

The `roles:` name in `ad-ludus/range-config.yml` must match `ludus ansible roles list` exactly.

```bash
ludus ansible roles list      # see the registered name
```

If it is registered as something other than `vulnerable_ad` (e.g. `th4ntis.vulnerable_ad`), either re-add it under the expected name or edit the `roles:` entries in the config. See [[Installing the Role]].

## ESC templates (ESC1–ESC4) or ESC7 did not get created

These steps install PowerShell modules from the PSGallery (`ADCSTemplate`, `PSPKI`), so the CA host needs internet **during deploy**. Causes and fixes:

- **No internet on the CA host** — the most common cause. You likely entered `ludus testing` mode (which blocks internet) before/during the first deploy. Run `ludus testing stop`, then re-apply:
  ```bash
  ludus range deploy -t user-defined-roles
  ```
- **The role swallowed the failure.** By default `vuln_ad_adcs_esc1_allow_fail: true` skips these steps with a warning and continues (ESC6/ESC8 still apply). To make it a hard error so you notice, set `vuln_ad_adcs_esc1_allow_fail: false` and redeploy.
- **CA is on a member server, not the DC.** ESC1–ESC4 and ESC7 only run on a DC (they need Enterprise Admin via `SYSTEM` on the DC). Move the CA to the DC, or accept that only ESC6/ESC8 apply. See [[Toggling ADCS ESC Paths]] and [[Range Configuration]].

Check the deploy log for the role's own note:
```bash
ludus range logs | grep -i -A2 "ESC\|template\|PSGallery\|adcs"
```

## The CA or ESC steps ran on the wrong host / twice

`vuln_ad_enable_adcs_esc: true` must be set on **exactly one** host. In the shipped config DC01 is `true`, SRV02 is `false`. If both are `true` you get two CAs. Fix the config and redeploy from template (toggling off does not remove an already-installed CA).

## I set a toggle to `false` but the vuln is still there

Expected. This role only **adds** misconfigurations — it never reverses them. A `false` toggle just stops re-creation on the next run. To actually remove a vuln:

- rebuild the VM from template: `ludus range rm -n "<range>-dc01" && ludus range deploy`, or
- undo it manually (ESC reversal commands are on [[Toggling ADCS ESC Paths]]).

## ESC7 fails: principal does not exist

`vuln_ad_adcs_esc7_principal` defaults to `lolth`, which is created by the AS-REP roast section. If you disabled `vuln_ad_enable_asreproast` or renamed the account, point ESC7 at an account that exists.

## RBCD / unconstrained delegation step was skipped

Both are configured **from the DC** and need the target member to be **domain-joined when the role runs**. If SRV02 had not finished joining, the step is skipped with a note. Re-run the roles stage once all hosts are up:

```bash
ludus range deploy -t user-defined-roles
```

Also confirm `vuln_ad_unconstrained_computers` (and `vuln_ad_rbcd_writable_targets`) are set in the **DC's** `role_vars`, not the member's. See [[Range Configuration]].

## Kerberos errors from Kali (clock skew / name resolution)

- Add the DC name to `/etc/hosts` (Kerberos needs names, not just IPs):
  ```bash
  echo "$DC DC01.spidersweb.local DC01 spidersweb.local" | sudo tee -a /etc/hosts
  ```
- Sync time to the DC: `sudo ntpdate $DC` or `sudo rdate -n $DC`.

## Can't reach the VMs at all

Bring up the WireGuard tunnel into your range:

```bash
ludus user wireguard > ludus.conf    # import into WireGuard, connect
ludus range access                   # per-VM access details
ludus range status                   # confirm VMs are deployed
```

## Deploy failed partway — just re-run it

Every task in this role is idempotent, and Ludus deploys are re-runnable. Fix the underlying cause (usually internet or a name mismatch) and run the roles stage again:

```bash
ludus range deploy -t user-defined-roles
```

For anything Ludus-level (templates, networking, Proxmox), see the official docs: <https://docs.ludus.cloud>.
