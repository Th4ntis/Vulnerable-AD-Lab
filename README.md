# Vulnerable AD lab

A deliberately vulnerable Active Directory environment for practising common attack
paths (Kerberoast, AS-REP, ADCS ESC1-8, RBCD, constrained/unconstrained delegation,
DCSync ACL, GPP cpassword, SMB/LDAP null sessions, NTLM relay, and more). There is
**one role** and **two deployment wrappers** that point at it, so the lab is defined
once and deployed the same way whether you use Ludus or your own hypervisor.

## The three folders

| Folder | What it is | Use it when |
|---|---|---|
| **`vulnerable_ad/`** | The Ansible **role** - the single source of truth for the misconfigurations it introduces. Assumes a domain already exists; it does not build one. | You never run this directly; the two wrappers below invoke it. |
| **`ad-ludus/`** | **Ludus** deployment: a range config (DC01 + SRV02 + Kali attacker) that provisions the VMs, builds the domain, and applies the role. | You deploy through Ludus. |
| **`ad-standalone/`** | **Proxmox / QEMU / VMware** deployment: playbooks that build the domain and apply the role over WinRM, plus per-platform inventories. | You built the VMs yourself on any non-Ludus hypervisor. |

```
vulnerable_ad/           # the role (canonical, one copy)
├── tasks/ defaults/ meta/ files/
├── README.md            # role overview
└── wiki/                # full lab documentation

ad-ludus/
├── range-config.yml     # DC01 + SRV02 + kali; applies vulnerable_ad to the targets
└── README.md

ad-standalone/
├── ansible.cfg          # roles_path=.. -> finds ../vulnerable_ad
├── requirements.yml
├── site.yml             # 10-domain then 20-vulns
├── plays/               # 10-domain.yml, 20-vulns.yml
├── inventory/           # proxmox.ini / qemu.ini / vmware.ini + group_vars/
└── README.md
```

## How they relate

`vulnerable_ad/` is the **role**: it describes *which misconfigurations to introduce*
but has no targets and does not build the domain. `ad-ludus/` and `ad-standalone/`
are the **harnesses** that stand up the VMs + domain and then apply the role. Both
reference the one canonical role outward (no copies), so editing `vulnerable_ad/`
once updates every deployment path.

```
                 vulnerable_ad/   (role: which vulns to introduce)
                  /            \
        ad-ludus/              ad-standalone/
        (Ludus flow)           (Proxmox / QEMU / VMware flow)
```

> [!important] The role does not build the domain
> `vulnerable_ad` assumes a forest already exists and only detects DC vs member.
> Ludus builds the domain via its `domain:` block; `ad-standalone/` builds it with
> `plays/10-domain.yml` (microsoft.ad). Either way, that happens before the role runs.

## Quick start

**Ludus**
```bash
cd ad-ludus
ludus ansible role add -d ../vulnerable_ad
ludus range config set -f range-config.yml
ludus range deploy
```

**Proxmox / QEMU / VMware** (build the Windows VMs first, then:)
```bash
cd ad-standalone
ansible-galaxy collection install -r requirements.yml   # first time only
# edit inventory/<platform>.ini and inventory/group_vars/all.yml
ansible-playbook site.yml -i inventory/proxmox.ini      # or qemu.ini / vmware.ini
```

See each folder's `README.md` for the full walkthrough, or the per-hypervisor,
end-to-end guides in `deploy-guides/` (Ludus, Proxmox, VMware, QEMU) that also cover
building the VMs.

## Notes

- **Keep the folders as siblings.** The wrappers depend on `../vulnerable_ad` being
  in place, so do not move `ad-ludus/` or `ad-standalone/` away from the role.
- **Domain Admin + internet** are needed during deploy (the role creates AD objects
  and stands up an Enterprise CA; ESC1 pulls PowerShell modules from PSGallery).
- **Isolated lab only.** This intentionally weakens AD security; never point it at a
  production domain or an internet-exposed network.
- The Kali attacker box is a plain VM here. Automated offensive tooling lives in the
  separate `Kali-Lab/` project.

---

## AI Assistance Disclaimer

Some of this project was developed with the assistance of **Claude Code**. AI was used
to help structure, and refine the documentation as well as the configuration here. All
AI-generated content was reviewed, tested, and validated by a human before inclusion.
Any errors are my own.
