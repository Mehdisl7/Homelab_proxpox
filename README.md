# 🛡️ Cybersecurity Homelab — Proxmox

A personal lab that reproduces a small, segmented enterprise network to practice
**Active Directory**, **penetration testing**, **digital forensics**, and detection
engineering across a **blue team / red team** workflow.

Every exercise follows the same loop: **attack → detect → fix → re-test**.

![Hypervisor](https://img.shields.io/badge/Proxmox_VE-9.3-E57000)
![Firewall](https://img.shields.io/badge/OPNsense-26.7-D94F00)
![SIEM](https://img.shields.io/badge/Wazuh-4.14-0057B8)
![Status](https://img.shields.io/badge/status-work_in_progress-yellow)

> ⚠️ **Isolated lab only.** The intentionally vulnerable machines are never exposed to the
> internet, and offensive techniques are only ever run against my own lab hosts.

---

## Table of Contents

- [Objectives](#-objectives)
- [Architecture](#-architecture)
- [Network Plan](#-network-plan)
- [Technology Stack](#-technology-stack)
- [Firewall Policy](#-firewall-policy)
- [Detection Engineering](#-detection-engineering)
- [Exercises](#-exercises)
- [Forensics](#-forensics)
- [Repository Layout](#-repository-layout)
- [Progress](#-progress)
- [Roadmap](#-roadmap)
- [Security Notes](#-security-notes)
- [References](#-references)

---

## Objectives

- Build a realistic, segmented enterprise architecture (AD, OPNsense, VLANs, VPN)
- Stand up a defensive stack (SIEM / EDR, IDS) and feed it real telemetry
- Reproduce known attack techniques, detect them, then remediate the underlying weakness
- Acquire and analyze a compromised machine without trusting it (forensics / DFIR)
- Document each step as verifiable, portfolio-ready evidence

The goal is **not** to collect tools, but to close the loop between an attack, its detection,
and its fix — the skill a SOC or detection-engineering role actually looks for.

---

## Architecture

The whole lab runs on a single Proxmox host (32 GB RAM, one physical NIC). Five VLANs sit behind
OPNsense; **no host reaches another VLAN without an explicit firewall rule**.

```
                        Home LAN (vmbr0) ── ISP router / admin workstation
                                 │
                                 │  NAT out  ·  WireGuard admin VPN in
                          ┌──────┴───────┐
                          │   OPNsense   │   routing · firewall · Suricata IDS · VPN
                          └──────┬───────┘
                                 │  802.1Q trunk (vmbr1, VLAN-aware, no physical port)
        ┌──────────┬────────────┼────────────┬────────────┐
     VLAN 10     VLAN 20     VLAN 30       VLAN 40      VLAN 50
     Servers      Clients       DMZ           SOC        Red team
   ┌─────────┐ ┌─────────┐ ┌──────────┐  ┌──────────┐ ┌──────────┐
   │ DC01    │ │ CL01    │ │ WEB01    │  │ WAZUH    │ │ KALI     │
   │ AD/DNS  │ │ Win 11  │ │ web app  │  │ SIEM     │ │ attacker │
   │ SRV01   │ │         │ │ (vuln.)  │  │ DFIR     │ │          │
   └─────────┘ └─────────┘ └──────────┘  └──────────┘ └──────────┘
        └────────── Wazuh agent logs & Suricata alerts ──────────┘
                              (forwarded via OPNsense)
```

**Why a single trunk?** The host only has one NIC, so `vmbr0` bridges to the home network and
`vmbr1` is an internal VLAN-aware bridge with no physical port. OPNsense carries all five VLANs
over that trunk and is the only path between zones.

**Kali has two positions**, switched by changing the VLAN tag of its NIC in Proxmox:
- **External attacker** → VLAN 50, only sees the DMZ.
- **Compromised host** → VLAN 20, subject to the same firewall rules as a real employee,
  which is what genuinely tests the segmentation.

---

## Network Plan

| VLAN | Zone | Subnet | Gateway | DHCP | DNS handed out |
|------|------|--------|---------|------|----------------|
| 10 | Servers | 10.10.10.0/24 | 10.10.10.1 | no | 10.10.10.10 (DC01) |
| 20 | Clients | 10.10.20.0/24 | 10.10.20.1 | .100–.199 | 10.10.10.10 (DC01) |
| 30 | DMZ | 10.10.30.0/24 | 10.10.30.1 | no | 10.10.30.1 |
| 40 | SOC | 10.10.40.0/24 | 10.10.40.1 | no | 10.10.40.1 |
| 50 | Red team | 10.10.50.0/24 | 10.10.50.1 | .100–.199 | 10.10.50.1 |
| VPN | Admin | 10.10.99.0/24 | 10.10.99.1 | no | 10.10.99.1 |

| ID | VM | OS | VLAN | IP | vCPU | RAM | Disk |
|----|----|----|------|----|------|-----|------|
| 100 | OPNSENSE | OPNsense 26.7 | trunk | .1 of each VLAN | 2 | 3 GB | 20 GB |
| 101 | DC01 | Windows Server 2022 | 10 | 10.10.10.10 | 2 | 3 GB | 60 GB |
| 102 | SRV01 | Windows Server 2022 | 10 | 10.10.10.20 | 2 | 3 GB | 60 GB |
| 120 | CL01 | Windows 11 Enterprise | 20 | DHCP | 2 | 4 GB | 64 GB |
| 130 | WEB01 | Debian 13 + Docker | 30 | 10.10.30.10 | 1 | 2 GB | 20 GB |
| 140 | WAZUH | Ubuntu Server 24.04 | 40 | 10.10.40.10 | 4 | 8 GB | 60 GB |
| 141 | DFIR | Ubuntu 24.04 Desktop | 40 | 10.10.40.20 | 4 | 9 GB | 120 GB |
| 150 | KALI | Kali Linux | 50 / 20 | DHCP | 2 | 4 GB | 40 GB |

Running everything at once needs ~36 GB, so VMs are started per **profile**:

| Profile | VMs powered on | RAM (incl. 2 GB for Proxmox) |
|---------|----------------|------------------------------|
| Core | OPNSENSE, DC01, WAZUH | 16 GB |
| Attack / detection | Core + SRV01, CL01, WEB01, KALI | 29 GB |
| Forensics | OPNSENSE, WAZUH, DFIR | 22 GB |

---

## Technology Stack

| Layer | Component | Version | Notes |
|-------|-----------|---------|-------|
| Hypervisor | Proxmox VE | 9.3 | ext4, dynamic disks, host CPU, no ballooning |
| Firewall / router | OPNsense | 26.7 | single page firewall rules (MVC), Dnsmasq + Unbound |
| IDS / IPS | Suricata (bundled) | — | detection first, then Divert mode for blocking |
| Remote access | WireGuard | — | only entry point into the lab |
| Directory | Windows Server + AD DS | 2022 | forest `corp.internal`, NetBIOS `CORP` |
| Clients | Windows 11 Enterprise | eval | domain-joined |
| SIEM / EDR | Wazuh | 4.14 | **not 5.0** — see note below |
| Windows telemetry | Sysmon | SwiftOnSecurity config | process, network, image-load events |
| Offensive | Kali Linux | rolling | repeatable tests via Atomic Red Team |
| Forensics | Volatility 3, Sleuth Kit, Hayabusa, Chainsaw | — | memory + disk + log timeline |

> **Version choices that matter**
> - **Wazuh 4.14, not 5.0. 
> - **Kerberos RC4 is disabled by default .

---

## Firewall Policy

The design is default-deny between zones. The key rule, present on every VLAN interface, blocks
traffic to all RFC 1918 ranges (`NET_PRIVES` alias = `10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16`).
This single rule protects the other VLANs, the home LAN, Proxmox, and the OPNsense interfaces at once.

Summary of what each zone is allowed to reach:

| From | Allowed to | Blocked |
|------|-----------|---------|
| Clients (20) | DC01 (AD ports), SRV01 (SMB), WEB01, Wazuh, internet (web) | every other private subnet |
| Servers (10) | DNS/NTP, Wazuh, internet (web) | every other private subnet |
| DMZ (30) | Wazuh, internet (web) | all internal subnets |
| SOC (40) | internet (web) | all internal subnets |
| Red team (50) | WEB01, internet (web) | all internal subnets |

Outbound NAT is automatic. All block rules log to **Firewall → Log Files → Live View**.

---

## Detection Engineering

Windows hosts ship Security, Sysmon, PowerShell, and Defender channels to Wazuh. An audit GPO
(`AUDIT-Lab`) enables the Kerberos, account-management, and directory-access subcategories that
most AD attacks depend on — without it, the SIEM is blind.

Custom rules live in `wazuh/local_rules.xml`. Highlights:

| Rule | Detects | Signal |
|------|---------|--------|
| 110001 | Directory replication by a non-machine account (DCSync) | Event 4662 + replication GUID |
| 110002 | RC4 service ticket for a user service account (Kerberoasting) | Event 4769, enc. type `0x17` |
| 110003 | **Honeytoken** service account touched | Event 4769 for `svc_backup` |
| 110004 | TGT issued without pre-auth (AS-REP roasting) | Event 4768, pre-auth type `0` |
| 110005 | Addition to a privileged group | Events 4728 / 4732 / 4756 |

The honeytoken rule (110003) is the most reliable detection: a never-used account that no legitimate
process has any reason to request, so it fires even when the ticket is AES, where the RC4-based rule
would miss it.

An optional active response (`firewall-drop`) can block a scanning source for 10 minutes — enabled
only after observing the attack without it.

> Rule logic has been validated against simulated events; validate against live events on your own
> DC with **Server management → Ruleset Test** before relying on it.

---

## Exercises

Each exercise is defense-focused: reproduce a known technique in a cadenced, repeatable way
(via [Atomic Red Team](https://github.com/redcanaryco/invoke-atomicredteam), keyed by MITRE ID),
confirm the SIEM sees it, then fix the weakness that made it possible.

| # | Technique (MITRE) | Position | Expected signal | Remediation |
|---|-------------------|----------|-----------------|-------------|
| 1 | Network discovery — T1046 | VLAN 50 | Suricata "ET SCAN", OPNsense blocks | Reduce exposed ports, verify segmentation |
| 2 | Web service exploitation — T1190 | VLAN 50 | Nginx log in Wazuh, Suricata | WAF (OWASP CRS), Divert mode |
| 3 | LLMNR/NBT-NS spoofing — T1557.001 | VLAN 20 | Almost nothing (intra-VLAN) | GPO: disable LLMNR/NBT-NS, SMB signing |
| 4 | AS-REP roasting — T1558.004 | VLAN 20 | Event 4768, rule 110004 | Restore pre-auth on the account |
| 5 | Kerberoasting — T1558.003 | VLAN 20 | Event 4769, rules 110002 / 110003 | gMSA, AES-only encryption |
| 6 | Password guessing — T1110.003 | VLAN 20 | Events 4625 / 4771 | Account lockout, long passwords |
| 7 | Secrets in a share — T1552.001 | VLAN 20 | Event 5140 (file-share audit) | Restrict ACL, remove the file |
| 8 | Local credential reuse — T1550.002 | VLAN 20 | 4624 type 3, 7045, Sysmon 1 | Windows LAPS, deny network logon to local accounts |
| 9 | Directory replication — T1003.006 | VLAN 20 | Event 4662, rule 110001 | Tiered admin, Protected Users group |

Exercise 3 is the most instructive: traffic between two hosts in the same VLAN never crosses
OPNsense, so the SIEM barely sees it — only GPO-based prevention protects here.

Each run is logged with a fiche in `exercices/` (start/end time, position, result, detection,
rule/log added, remediation, re-test result, evidence).

---

## Forensics

After an exercise, the DFIR workstation reconstructs what happened from evidence, without trusting
the compromised host. Proxmox makes acquisition clean because evidence is taken from **outside** the VM:

| Evidence | Method |
|----------|--------|
| Memory | `qm monitor <vmid>` → `dump -b …/mem.raw` |
| Disk (snapshot) | `qm snapshot <vmid> incident` |
| Disk (dead copy) | `qemu-img convert -O raw <disk> …/disk.raw`, mounted read-only |
| Centralized logs | Export from Wazuh (CSV / JSON) |
| Network | OPNsense **Packet Capture** → Wireshark |

Analysis builds a single timeline (Sleuth Kit `mactime` + Hayabusa), inspects memory with
Volatility 3 (`pslist`, `netscan`, `malfind`), and correlates it with Wazuh alerts and the capture.
Each incident ends in a report in `forensic/`.

---

## Repository Layout

```
.
├── README.md
├── architecture/        # diagrams, addressing plan
├── proxmox/             # install notes, /etc/network/interfaces
├── opnsense/            # exported rules, VLANs, WireGuard config (secrets stripped)
├── active-directory/    # PowerShell build scripts, audit GPO
├── wazuh/               # local_rules.xml, agent.conf, active-response
├── exercices/           # one fiche per technique (attack/detect/fix)
└── forensic/            # incident reports
```

---




## 🗺️ Roadmap

| Week | Goal | Portfolio evidence |
|------|------|--------------------|
| 1 | Proxmox, bridges, ISOs | Console screenshots, network diagram |
| 2 | OPNsense: VLANs, firewall, VPN | Rule table, segmentation test |
| 3 | Suricata, first detection | Alert on a scan, with the log |
| 4 | Active Directory + members | Domain diagram, audit GPO |
| 5 | Wazuh, agents, Sysmon | Dashboard with live agents |
| 6 | AD rules + first exercises | Exercises 1, 4, 5 documented |
| 7 | Advanced exercises + fixes | Exercises 6–9 documented |
| 8 | One full forensic incident | End-to-end incident report |

Later chapters: migrate Wazuh to 5.0 and rewrite rules in Sigma, add a Zeek sensor, automate the
AD build with [GOAD](https://github.com/Orange-Cyberdefense/GOAD), move Suricata to blocking mode on the DMZ.

---

##  Security Notes

- **Never commit secrets.** Passwords, private WireGuard keys, and raw config exports are kept out
  of the repo (see `.gitignore`); committed configs use placeholders.
- The lab is reachable only through the WireGuard VPN; no ports are forwarded on the home router.
- Snapshots named `clean` are taken after each VM is configured, so every exercise starts from a
  known-good state.

---

## References

- [Proxmox VE](https://pve.proxmox.com/wiki/Main_Page) ·
  [OPNsense docs](https://docs.opnsense.org/) ·
  [Wazuh docs](https://documentation.wazuh.com/)
- [MITRE ATT&CK](https://attack.mitre.org/) ·
  [Atomic Red Team](https://github.com/redcanaryco/invoke-atomicredteam) ·
  [GOAD](https://github.com/Orange-Cyberdefense/GOAD)

---

# Licsence MIT
