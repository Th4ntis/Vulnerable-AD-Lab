# ludus_vulnerable_ad

An Ansible role for **[Ludus](https://docs.ludus.cloud)** that deliberately introduces common Active Directory misconfigurations onto Windows Server VMs so you can practice attacking them. Every vulnerability class is an independent toggle, so you can build anything from a single-primitive lab to a full anonymous-recon → Domain Admin chain, plus the AD CS (ESC) and NTLM-relay side-quests.

> ⚠️ **Isolated lab / cyber range only.** This role disables SMB/LDAP signing, enables null sessions, plants crackable credentials, and makes a CA exploitable. **Never** run it on a production, corporate, or internet-reachable machine. Only use it in a Ludus range you own and are authorized to test.

## Start here

| I want to… | Go to |
|---|---|
| Check what I need before I begin | [[Prerequisites]] |
| Install the role on my Ludus server | [[Installing the Role]] |
| Build a range and deploy the lab, start to finish | [[Deploying on Ludus]] |
| Understand / customize the range config | [[Range Configuration]] |
| Deploy on Proxmox / QEMU / VMware instead of Ludus | [[Deploying without Ludus]] |
| Turn individual vulnerabilities on and off | [[Toggling Vulnerabilities]] |
| Toggle the AD CS **ESC** paths specifically | [[Toggling ADCS ESC Paths]] |
| Attack the lab (walkthrough) | [[Attack Paths]] |
| Confirm the vulns actually took | [[Verifying the Lab]] |
| Something went wrong | [[Troubleshooting]] |

## Lab at a glance (defaults)

The shipped `range-config.yml` (in the `ad-ludus/` folder) builds the most consolidated setup that still covers every technique: **2 targets + 1 attacker**.

| Host | Role | IP (`10.<range>.10.x`) | What it holds |
|---|---|---|---|
| **DC01** | primary DC **+** AD CS CA | `.10` | Every domain-level vuln and all ADCS ESCs (1,2,3,4,6,7,8), plus host-level SMB vulns |
| **SRV02** | domain member | `.11` | NTLM-relay target (SMB signing off) and the unconstrained-delegation box |
| **kali** | attacker | `.99` | Not domain-joined, **no** vuln role — the box you attack *from* |

| Setting | Value |
|---|---|
| Domain | `spidersweb.local` (NetBIOS `SPIDERSWEB`) |
| CA common name | `vuln-lab-CA` |
| Vulnerable cert templates | `VulnESC1` `VulnESC2` `VulnESC3` `VulnESC4` |
| Role name (as registered) | `vulnerable_ad` (namespace `th4ntis`) |
| Default base template | `win2022-server-x64-template`, `kali-x64-desktop-template` |

## 60-second quick start

```bash
# 1) install the role on the Ludus host (see Installing the Role)
ludus ansible roles add -d /path/to/AD-Lab/vulnerable_ad

# 2) point your range at the shipped config and deploy (see Deploying on Ludus)
ludus range config set -f range-config.yml
ludus range deploy

# 3) watch it build
ludus range logs -f
```

## What it creates

The full matrix of vulnerabilities and their toggles lives on [[Toggling Vulnerabilities]]. In short: Kerberoast, AS-REP roast, passwords in `description`, LDAP/SMB null sessions, NTLM/LDAP relay + coercion, DCSync ACL, GPP cpassword, (un)constrained delegation, RBCD, and AD CS **ESC1–ESC8**.

---

Some of this project was developed with the assistance of **Claude Code**. All AI-generated content was reviewed, tested, and validated by a human before inclusion. Any errors are my own.
