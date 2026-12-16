---
tags: [ad, lab, vmware, deploy]
---

# Deploy the vulnerable_ad lab on VMware

You build the VMs in VMware (Workstation, Fusion, or ESXi/vSphere), then the
`../ad-standalone/` project builds the domain and applies the role over WinRM.

Uses: `../ad-standalone/` with `inventory/vmware.ini`.

---

## Prerequisites

- VMware Workstation / Fusion / Player, or ESXi / vSphere.
- A Windows Server 2019/2022 ISO, or a prebuilt template/OVA to clone.
- A control node (your machine) with Ansible.
- A lab network all VMs share. Use a **host-only** or **custom LAN segment** (for an
  isolated lab) or **bridged** (if you want LAN access). Do not isolate the VMs from
  each other - the DC and member must talk.

---

## Step 1 - Create the two Windows VMs

For **DC01** and **SRV02** (repeat for each), from ISO or by cloning a template:

1. **New VM**: Guest OS = Windows Server 20xx, 4-6 GB RAM for DC01, 2-4 GB for SRV02,
   60 GB disk.
2. **Network adapter**: attach both VMs to the **same** network (host-only vmnet,
   custom segment, or bridged - just the same one).
3. **Install Windows Server** from the ISO (skip if cloning a template).
4. Install **VMware Tools** inside Windows.

Suggested IPs (match `inventory/vmware.ini`): DC01 = `192.168.1.10`,
SRV02 = `192.168.1.11`. Adjust to your lab segment.

---

## Step 2 - Set a static IP and enable WinRM (on each Windows VM)

Log in as the local Administrator and run PowerShell **as Administrator**:

```powershell
# Static IP (adjust to your segment; .10 for DC01, .11 for SRV02)
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 192.168.1.10 `
  -PrefixLength 24 -DefaultGateway 192.168.1.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.1.1

# Enable WinRM for Ansible (NTLM over HTTP 5985)
Enable-PSRemoting -Force
Set-Item WSMan:\localhost\Service\Auth\Negotiate -Value $true
Get-NetFirewallRule -Name "WINRM-HTTP-In-TCP*" | Enable-NetFirewallRule
```

> The VMware NIC is often `Ethernet0`; confirm with `Get-NetAdapter`.

Confirm from the control node once both are up:

```bash
nc -vz 192.168.1.10 5985
nc -vz 192.168.1.11 5985
```

---

## Step 3 - (Optional) Kali attacker

Add a Kali VM on the same network segment (for example `192.168.1.99`). No role is
applied here; use the separate `Kali-Lab/` project if you want its tooling.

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
# set the VM IPs to match your segment
$EDITOR inventory/vmware.ini           # dc01 -> 192.168.1.10, srv02 -> 192.168.1.11

# set dc_ip to the DC's IP and CHANGE the passwords
$EDITOR inventory/group_vars/all.yml
```

(The shipped `group_vars/all.yml` defaults `dc_ip` to `10.0.10.10`; set it to your
DC's actual IP, e.g. `192.168.1.10`.)

---

## Step 6 - Deploy

```bash
ansible-playbook site.yml -i inventory/vmware.ini
```

`10-domain.yml` promotes DC01 and joins SRV02 (each reboots); `20-vulns.yml` applies
the role and stands up the Enterprise CA.

---

## Step 7 - Verify

RDP to DC01 and run the checks in `../vulnerable_ad/wiki/Verifying-the-Lab.md`.

## Troubleshooting

- **WinRM `UNREACHABLE`**: wrong NIC name in Step 2, port 5985 closed, or wrong IP.
- **`Permission denied`**: password in `group_vars/all.yml` does not match the VM's
  local Administrator.
- **Domain join fails**: the two VMs are on different vmnets, or `dc_ip` is wrong.
- More: `../vulnerable_ad/wiki/Troubleshooting.md`.
