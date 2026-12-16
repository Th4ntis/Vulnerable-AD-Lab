---
tags: [ad, lab, proxmox, deploy]
---

# Deploy the vulnerable_ad lab on Proxmox

You build the VMs on Proxmox, then the `../ad-standalone/` project builds the domain
and applies the role over WinRM.

Uses: `../ad-standalone/` with `inventory/proxmox.ini`.

---

## Prerequisites

- A Proxmox VE node you can create VMs on.
- A Windows Server 2019/2022 ISO uploaded to Proxmox storage, plus the VirtIO driver
  ISO (`virtio-win.iso`), or a prebuilt Windows template to clone.
- A control node (your machine) with Ansible.
- All lab VMs on one bridge/subnet (default examples use `10.0.10.0/24`).

---

## Step 1 - Create the two Windows VMs

For **DC01** and **SRV02** (repeat for each), either clone a template or create from ISO:

1. **Create VM**: BIOS/UEFI as your template expects, disk on `local-lvm` (SCSI,
   VirtIO SCSI controller), NIC on `vmbr0` (VirtIO), 4-6 GB RAM for DC01, 2-4 GB for
   SRV02.
2. **Install Windows Server** from the ISO (mount `virtio-win.iso` as a second CD to
   load the SCSI/NIC drivers during setup). Skip this if cloning a template.
3. Install **qemu-guest-agent** inside Windows (optional, lets Proxmox read the IP).

Suggested names/IPs (match `inventory/proxmox.ini`): DC01 = `10.0.10.10`,
SRV02 = `10.0.10.11`.

---

## Step 2 - Set a static IP and enable WinRM (on each Windows VM)

Log in as the local Administrator and run PowerShell **as Administrator**:

```powershell
# Static IP (adjust to your bridge/subnet; .10 for DC01, .11 for SRV02)
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.10.10 `
  -PrefixLength 24 -DefaultGateway 10.0.10.1
# DNS: DC01 can point at itself/your resolver for now; the playbook repoints SRV02 at the DC
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.0.10.1

# Enable WinRM for Ansible (NTLM over HTTP 5985 - fine for an isolated lab)
Enable-PSRemoting -Force
Set-Item WSMan:\localhost\Service\Auth\Negotiate -Value $true
Get-NetFirewallRule -Name "WINRM-HTTP-In-TCP*" | Enable-NetFirewallRule
```

Confirm from the control node once both are up:

```bash
nc -vz 10.0.10.10 5985
nc -vz 10.0.10.11 5985
```

> Keep both VMs on the same bridge so the member can reach the DC during the join.

---

## Step 3 - (Optional) Kali attacker

Create a Kali VM on the same bridge (for example `10.0.10.99`). It needs no role here;
if you want the tooling installed automatically, use the separate `Kali-Lab/` project.

---

## Step 4 - Prepare the control node

```bash
cd AD-Lab/ad-standalone
ansible-galaxy collection install -r requirements.yml
pip install "pywinrm>=0.4.3"
```

---

## Step 5 - Configure inventory and variables

```bash
# set the VM IPs
$EDITOR inventory/proxmox.ini          # dc01 -> 10.0.10.10, srv02 -> 10.0.10.11

# set dc_ip and CHANGE the passwords to your VMs' local Administrator password
$EDITOR inventory/group_vars/all.yml
```

If your template exposes WinRM over HTTPS only, adjust `inventory/group_vars/windows.yml`
(`ansible_port: 5986`).

---

## Step 6 - Deploy

```bash
ansible-playbook site.yml -i inventory/proxmox.ini
```

This runs `10-domain.yml` (promote DC01, join SRV02 - each step reboots) then
`20-vulns.yml` (apply the role and stand up the Enterprise CA). Expect it to take a
while; the VMs reboot twice during the domain build.

---

## Step 7 - Verify

RDP to DC01 and run the checks in `../vulnerable_ad/wiki/Verifying-the-Lab.md`.

## Troubleshooting

- **WinRM `UNREACHABLE`**: port 5985 not open or IP wrong - recheck Step 2.
- **`Permission denied`**: the password in `group_vars/all.yml` does not match the VM's
  local Administrator.
- **Domain join fails**: SRV02 cannot resolve/reach the DC - confirm both are on the
  same bridge and `dc_ip` is correct.
- More: `../vulnerable_ad/wiki/Troubleshooting.md`.
