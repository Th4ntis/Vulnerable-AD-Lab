# Deploying without Ludus

Prefer Proxmox, QEMU/KVM, or VMware over Ludus? The **`ad-standalone/`** project (a
sibling of the role, in `AD-Lab/`) deploys the exact same lab with plain Ansible. The
`vulnerable_ad` role is unchanged; `ad-standalone/` just replaces the three things Ludus
did for you:

1. **VM provisioning** - you build the VMs yourself.
2. **Domain build** - `plays/10-domain.yml` promotes the DC and joins the member
   (via the `microsoft.ad` collection), replacing Ludus's `domain:` block.
3. **Inventory + connection** - you edit a per-platform inventory and `group_vars/`.

The vulnerability concepts, toggles, and attack paths are identical to the Ludus flow -
see [[Prerequisites]], [[Toggling Vulnerabilities]], [[Toggling ADCS ESC Paths]], and
[[Attack Paths]].

## Full step-by-step, per hypervisor

Each guide is end-to-end: it covers building the VMs on that platform, enabling WinRM,
and running the deploy.

- ➡️ **[deploy-guides/Deploy-on-Proxmox.md](../../deploy-guides/Deploy-on-Proxmox.md)**
- ➡️ **[deploy-guides/Deploy-on-VMware.md](../../deploy-guides/Deploy-on-VMware.md)**
- ➡️ **[deploy-guides/Deploy-on-QEMU.md](../../deploy-guides/Deploy-on-QEMU.md)**

For the project's own reference (files, variables, how it maps to Ludus), see
`ad-standalone/README.md`.

## Related

- Confirm the vulns landed: [[Verifying the Lab]]
- Using Ludus instead? [[Deploying on Ludus]]
- Something broke: [[Troubleshooting]]
