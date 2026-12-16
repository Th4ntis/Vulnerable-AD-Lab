# Deploy guides

End-to-end, step-by-step instructions for standing up the `vulnerable_ad` lab on each
hypervisor. Each file is self-contained: it covers building the VMs on that platform,
then deploying the lab.

| Hypervisor | Guide | Flow it uses |
|---|---|---|
| Ludus | [Deploy-on-Ludus.md](Deploy-on-Ludus.md) | `../ad-ludus/` (Ludus does everything) |
| Proxmox | [Deploy-on-Proxmox.md](Deploy-on-Proxmox.md) | `../ad-standalone/` (inventory/proxmox.ini) |
| VMware | [Deploy-on-VMware.md](Deploy-on-VMware.md) | `../ad-standalone/` (inventory/vmware.ini) |
| QEMU/KVM | [Deploy-on-QEMU.md](Deploy-on-QEMU.md) | `../ad-standalone/` (inventory/qemu.ini) |

Target topology for all of them: **DC01** (primary DC + CA), **SRV02** (member), and
an optional **kali** attacker box. The role documentation lives in
`../vulnerable_ad/README.md` and `../vulnerable_ad/wiki/`.

> Isolated lab only. This intentionally weakens AD security; never attach it to a
> production domain or an internet-reachable network.
