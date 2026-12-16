# Range Configuration

How the shipped `range-config.yml` is laid out, what each part does, and how to customize or scale it. The range config is **Ludus/lab scaffolding** — it lives in the `ad-ludus/` folder (a sibling of the role) and *applies* the role to VMs. It is not part of the Ansible role itself. Run the `ludus range config` commands on this page from that folder.

## The shipped layout: 2 targets + 1 attacker

```
DC01   10.<range>.10.10   primary DC + AD CS CA   all domain vulns + all ESCs + host SMB vulns
SRV02  10.<range>.10.11   domain member          relay target + unconstrained-delegation box
kali   10.<range>.10.99   attacker               not domain-joined, no vuln role
```

This is the most consolidated setup that still exercises every technique. IPs are `10.<your-range-number>.<vlan>.<ip_last_octet>`.

## Anatomy of a VM entry

```yaml
ludus:
  - vm_name: "{{ range_id }}-dc01"     # {{ range_id }} is filled in by Ludus
    hostname: "DC01"
    template: win2022-server-x64-template   # must match `ludus templates list`
    vlan: 10
    ip_last_octet: 10                   # -> 10.<range>.10.10
    ram_gb: 6
    cpus: 4
    windows:
      sysprep: true
    domain:
      fqdn: spidersweb.local
      role: primary-dc                  # primary-dc | member
    roles:
      - vulnerable_ad                   # must match `ludus ansible roles list`
    role_vars:
      vuln_ad_enable_adcs_esc: true     # per-VM overrides of defaults/main.yml
      vuln_ad_unconstrained_computers: ['SRV02']
```

Key fields:

| Field | Meaning |
|---|---|
| `template` | Base image to clone. Must exist and be built. |
| `domain.role` | `primary-dc` promotes a DC; `member` joins the domain. |
| `roles` | Ansible roles Ludus applies after domain setup. |
| `role_vars` | Per-VM overrides for any variable in the role's `defaults/main.yml`. This is where toggling happens — see [[Toggling Vulnerabilities]]. |

## The three things to check before deploying

1. **Template names** (`template:`) match `ludus templates list`.
2. **Role name** (`roles:`) matches `ludus ansible roles list` (see [[Installing the Role]]).
3. **CA placement** — `vuln_ad_enable_adcs_esc: true` is set on **exactly one** host (DC01 in the shipped config), and `false` elsewhere. See [[Toggling ADCS ESC Paths]].

## Why the ESC master switch is per-VM

The role's `tasks/main.yml` applies **AD-object tasks only on a Domain Controller** (it auto-detects DC vs. member), while **host-level tasks** (SMB signing, null sessions, spooler) run on *every* VM the role is applied to. So:

- Add the role to a VM → that host gets the host-level SMB/relay vulns automatically.
- Set `vuln_ad_enable_adcs_esc: true` on the host you want to be the CA — and only that one.

In the shipped config, DC01 has it `true`, SRV02 has it `false`.

## Unconstrained delegation is configured *from the DC*

Flagging a computer for unconstrained delegation needs Domain Admin rights, which only apply on the DC. So you name the member hosts in the **DC's** `role_vars`, not the member's:

```yaml
# on DC01:
role_vars:
  vuln_ad_unconstrained_computers: ['SRV02']
```

The same pattern applies to RBCD targets (`vuln_ad_rbcd_writable_targets`) — the writable-object grant runs on the DC and names the member computer. The target must already be domain-joined when the role runs, or the step is skipped with a note.

## Customizing

### Change the domain, IPs, or specs
Edit `fqdn`, `ip_last_octet`, `vlan`, `ram_gb`, `cpus`. If you change the domain name, remember the attack walkthrough and verification commands reference `spidersweb.local`.

### Add a third Windows host
Copy the SRV02 block, give it a new `vm_name`/`hostname` and `ip_last_octet`, set `domain.role: member`, add `roles: [vulnerable_ad]`. It inherits all host-level vulns; leave `vuln_ad_enable_adcs_esc: false` on it. Because host-level tasks run on every host, you make up to three servers vulnerable just by adding the role to each.

### Put the CA on a member server instead of the DC
Set `vuln_ad_enable_adcs_esc: true` on the member and `false` on the DC. **Caveat:** ESC1–ESC4 and ESC7 only run on a DC (they need directory writes in the Configuration partition, done as `SYSTEM` on the DC). On a member server those steps are skipped, so you would get only ESC6 and ESC8 unless you supply Enterprise Admin credentials and adapt the task. For the full ESC set, keep the CA on the DC. See [[Toggling ADCS ESC Paths]].

### Attacker tooling
The kali block ships with no tooling role. Add one (for example `badsectorlabs.ludus_commando` if installed), use the separate `Kali-Lab/` project, or install tools yourself. The block intentionally sets `testing: { block_internet: false }` so tooling can update.

## Deploy it

```bash
ludus range config set -f range-config.yml
ludus range deploy
```

See [[Deploying on Ludus]] for the full lifecycle.
