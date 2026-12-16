---
tags: [ad, lab, qemu, kvm, libvirt, deploy]
---

# Deploy the vulnerable_ad lab on QEMU/KVM

You build the VMs with QEMU/KVM (via libvirt), then the `../ad-standalone/` project
builds the domain and applies the role over WinRM.

Uses: `../ad-standalone/` with `inventory/qemu.ini`.

> [!important] Networking
> AD needs DC01 and SRV02 to talk to each other (DNS + domain join). Use **libvirt
> networking** (the default NAT network `virbr0`, or a dedicated isolated network) so
> the guests share a subnet. Do **not** use plain QEMU user-mode (SLIRP) networking -
> it isolates guests and the domain join will fail.

---

## Prerequisites

- A Linux host with KVM + libvirt (`virsh`, `virt-install`) and `virt-viewer`/`virt-manager`.
- A Windows Server 2019/2022 ISO, and the VirtIO driver ISO (`virtio-win.iso`).
- A control node with Ansible (can be the same host).

---

## Step 1 - Pick a libvirt network

The default NAT network lets guests reach each other and the internet:

```bash
virsh net-list --all
virsh net-start default 2>/dev/null; virsh net-autostart default
virsh net-dumpxml default        # note the subnet, e.g. 192.168.122.0/24
```

Use that subnet for the lab, or define an isolated one. The examples below assume the
`10.0.10.0/24` scheme from `inventory/qemu.ini`; adjust the IPs to match whatever your
network uses (for the default network that is usually `192.168.122.x`).

---

## Step 2 - Create the two Windows VMs

Repeat for **DC01** and **SRV02** (adjust `--name`, `--vcpus`, `--ram`, disk path):

```bash
virt-install \
  --name dc01 --ram 6144 --vcpus 4 \
  --disk path=/var/lib/libvirt/images/dc01.qcow2,size=60,bus=virtio \
  --cdrom /path/to/windows_server.iso \
  --disk path=/path/to/virtio-win.iso,device=cdrom \
  --network network=default,model=virtio \
  --os-variant win2k22 --graphics spice
```

During Windows setup, load the VirtIO storage + NIC drivers from the second CD. Repeat
for `srv02` (2 vCPU / 4 GB is fine). Install the VirtIO guest agent inside Windows if
you want.

---

## Step 3 - Set a static IP and enable WinRM (on each Windows VM)

Open the console (`virt-viewer dc01`), log in as the local Administrator, and run
PowerShell **as Administrator**:

```powershell
# Static IP (adjust to your libvirt subnet; .10 for DC01, .11 for SRV02)
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.10.10 `
  -PrefixLength 24 -DefaultGateway 10.0.10.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.0.10.1

# Enable WinRM for Ansible (NTLM over HTTP 5985)
Enable-PSRemoting -Force
Set-Item WSMan:\localhost\Service\Auth\Negotiate -Value $true
Get-NetFirewallRule -Name "WINRM-HTTP-In-TCP*" | Enable-NetFirewallRule
```

Find a VM's IP from the host if you used DHCP instead of static:

```bash
virsh domifaddr dc01
```

Confirm reachability from the control node:

```bash
nc -vz 10.0.10.10 5985
nc -vz 10.0.10.11 5985
```

---

## Step 4 - (Optional) Kali attacker

`virt-install` a Kali guest on the same libvirt network (for example `10.0.10.99`). No
role is applied here; use the separate `Kali-Lab/` project for its tooling (that
project's QEMU guide covers a single Kali box).

---

## Step 5 - Prepare the control node

```bash
cd AD-Lab/ad-standalone
ansible-galaxy collection install -r requirements.yml
pip install "pywinrm>=0.4.3"
```

---

## Step 6 - Configure inventory and variables

```bash
# set the VM IPs to match your libvirt subnet
$EDITOR inventory/qemu.ini             # dc01 + srv02 IPs

# set dc_ip to the DC's IP and CHANGE the passwords
$EDITOR inventory/group_vars/all.yml
```

---

## Step 7 - Deploy

```bash
ansible-playbook site.yml -i inventory/qemu.ini
```

`10-domain.yml` promotes DC01 and joins SRV02 (each reboots); `20-vulns.yml` applies
the role and stands up the Enterprise CA.

---

## Step 8 - Verify

Open DC01's console or RDP in, and run the checks in
`../vulnerable_ad/wiki/Verifying-the-Lab.md`.

## Troubleshooting

- **Domain join / DNS fails**: you are on user-mode (SLIRP) networking - switch to a
  libvirt network so the guests share a subnet (see the note at the top).
- **WinRM `UNREACHABLE`**: port 5985 closed or wrong IP; `virsh domifaddr` to confirm.
- **`Permission denied`**: password in `group_vars/all.yml` does not match the VM's
  local Administrator.
- More: `../vulnerable_ad/wiki/Troubleshooting.md`.
