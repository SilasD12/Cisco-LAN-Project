# Small Business Enterprise LAN Design & Implementation

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer%208.2+-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Networking](https://img.shields.io/badge/Focus-Enterprise%20LAN%20%26%20Security-2E8B57?style=flat-square)
![IPv4](https://img.shields.io/badge/Protocol-IPv4%20%2F%20SSHv2%20%2F%20WPA2--AES-0A66C2?style=flat-square)
![Status](https://img.shields.io/badge/Status-Lab%20Complete%20%7C%20Documenting-F59E0B?style=flat-square)

> **Executive Summary:** Designed, configured, secured, and verified an end-to-end small business Local Area Network (LAN) with wired and wireless connectivity, centralized network services, device hardening, and automated configuration backup/recovery using Cisco IOS in Packet Tracer.

---

## Project Overview

This project simulates a production-ready small business network built to support wired workstations, wireless enterprise clients, shared peripherals, and core infrastructure services while maintaining secure remote administration and external WAN connectivity.

### Key Objectives Accomplished
- **IPv4 Addressing & Subnetting:** Implemented a `/20` internal LAN (`172.16.0.0/20`) with a 100-address static reservation for network infrastructure and a `/30` WAN point-to-point link (`13.13.13.0/30`) to the ISP.
- **Router & Switch Hardening:** Configured SSHv2 remote management (1024-bit RSA), role-based administrative access, brute-force login blocking, encrypted secrets, MOTD banners, exec timeouts, and Layer 2 port security (`sticky` MAC learning, `shutdown` violation mode, unused port disabling).
- **Centralized Server Services:** Deployed and hardened server-based **DHCP**, **DNS**, **NTP** (with router authentication), **HTTP**, and **TFTP** services.
- **Enterprise Wireless LAN (WLAN):** Configured a Cisco Wireless LAN Controller (WLC) and Lightweight Access Point (LWAP) delivering WPA2-PSK (AES) wireless access integrated with centralized DHCP.
- **Disaster Recovery & Maintenance:** Upgraded switch IOS via TFTP and backed up router and switch startup configurations to the TFTP server.
- **End-to-End Verification:** Validated wired, wireless, local service, and external WAN/ISP (`209.165.200.2` and `8.8.8.8`) reachability.

---

## Network Topology

```mermaid
flowchart TB
    subgraph WAN["External / ISP Network"]
        ISP_PC["ISP Connected Device<br/>209.165.200.2/30"]
        GDNS["Google DNS<br/>8.8.8.8"]
        ISP_RTR["ISP Router<br/>209.165.200.1/30"]
        ISP_PC --- GDNS --- ISP_RTR
    end

    subgraph LAN["Company LAN (172.16.0.0/20)"]
        R1["Company LAN Router (R1)<br/>G0/1: 172.16.0.1/20"]
        S1["Core Switch (S1)<br/>Mgmt: 172.16.0.2/20"]
        SRV["Infrastructure Server<br/>DHCP / DNS / NTP / HTTP / TFTP<br/>Fa0/1: 172.16.0.3/20"]
        PRN["Network Printer<br/>Fa0/2: 172.16.0.4/20"]
        WLC["Wireless LAN Controller<br/>TTCWireless<br/>G0/2: 172.16.0.5/20"]
        LWAP["Lightweight Access Point<br/>Fa0/4: 172.16.0.6/20"]

        subgraph WIRED["Wired Workstations (DHCP)"]
            PCA["PC-A (Fa0/5)"]
            PCB["PC-B (Fa0/6)"]
            PCC["PC-C (Fa0/7)"]
        end

        subgraph WIRELESS["Wireless Clients (SSID: TTC Secure | WPA2-AES | DHCP)"]
            TAB["Tablet PC"]
            PHN["Smartphone"]
            LAP["Wireless Laptop"]
        end

        R1 ---|"G0/1 ↔ G0/1"| S1
        S1 --- SRV
        S1 --- PRN
        S1 --- WLC
        S1 --- LWAP
        S1 --- PCA
        S1 --- PCB
        S1 --- PCC
        LWAP -.->|"WPA2-PSK / AES"| TAB
        LWAP -.->|"WPA2-PSK / AES"| PHN
        LWAP -.->|"WPA2-PSK / AES"| LAP
    end

    ISP_RTR ===|"Serial S0/0/0<br/>13.13.13.0/30"| R1
```

<!-- TODO: Once you capture your Packet Tracer topology screenshot, uncomment the line below -->
<!-- ![Packet Tracer Network Topology](assets/screenshots/01-topology-overview.png) -->

---

## Technical Skills & Technologies

| Domain | Technologies & Concepts Demonstrated |
| :--- | :--- |
| **Routing & Switching** | Cisco IOS CLI, IPv4 Subnetting (`/20`, `/30`), Default Gateway & WAN Serial Routing, SVI Management, IOS Upgrade via TFTP |
| **Network Security** | SSHv2 (1024-bit RSA), Brute-Force Login Blocking, `service password-encryption`, `enable secret`, Switchport Security (`sticky`, `max 1`, `shutdown`), Unused Port Shutdown, Legal MOTD Banners |
| **Core Services** | Server-Based DHCP (with Static Exclusions), DNS Records, Authenticated NTP Synchronization, HTTP Web Service, TFTP Config Backup & Recovery, Syslog Timestamps |
| **Wireless Networking** | Cisco Wireless LAN Controller (WLC), Lightweight Access Point (LWAP) Association & AP Groups, WPA2-PSK with AES Encryption |
| **Tools & Troubleshooting** | Cisco Packet Tracer 8.2+, `ping`, `ssh`, `show` verification commands, Layer 1–7 fault isolation |

---

## IPv4 Addressing Summary

- **Internal Network:** `172.16.0.0/20` (`255.255.240.0`)
- **Static Infrastructure Range (DHCP Excluded):** `172.16.0.1` – `172.16.0.100`
- **Dynamic DHCP Pool Range:** `172.16.0.101` – `172.16.15.254`

| Device | Interface / Port | IPv4 Address | Subnet Mask | Default Gateway | Assignment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Company LAN Router** | `G0/1` | `172.16.0.1` | `255.255.240.0` | N/A | Static |
| **ISP / WAN Link** | `S0/0/0` | `13.13.13.2` | `255.255.255.252` | N/A | Static |
| **Core Switch** | `G0/1` (SVI) | `172.16.0.2` | `255.255.240.0` | `172.16.0.1` | Static |
| **Infrastructure Server** | `Fa0/1` | `172.16.0.3` | `255.255.240.0` | `172.16.0.1` | Static |
| **Network Printer** | `Fa0/2` | `172.16.0.4` | `255.255.240.0` | `172.16.0.1` | Static |
| **Wireless LAN Controller** | `G0/2` | `172.16.0.5` | `255.255.240.0` | `172.16.0.1` | Static |
| **Lightweight AP (LWAP)** | `Fa0/4` | `172.16.0.6` | `255.255.240.0` | `172.16.0.1` | Static |
| **PC-A, PC-B, PC-C** | `Fa0/5` – `Fa0/7` | Dynamic | `255.255.240.0` | `172.16.0.1` | DHCP |
| **Tablet, Smartphone, Laptop** | Wireless NIC | Dynamic | `255.255.240.0` | `172.16.0.1` | DHCP |

---

## Project Documentation

Explore the detailed engineering documentation for each phase of the build:

1. **[Network Design & IPv4 Addressing](docs/01-network-design-and-addressing.md)** — Subnetting plan, port allocation, and physical cabling design.
2. **[Router Administration & Security](docs/02-router-configuration.md)** — SSHv2, brute-force login protection, NTP authentication, and hardening.
3. **[Switch Administration & Layer 2 Security](docs/03-switch-configuration.md)** — Port security, unused port shutdown, SSHv2, and IOS 15 upgrade.
4. **[Server Services (DHCP, DNS, NTP, HTTP, TFTP)](docs/04-server-services.md)** — Core infrastructure services and service-level hardening.
5. **[Wireless LAN Configuration (WLC & LWAP)](docs/05-wireless-lan.md)** — Centralized wireless controller setup, WPA2-PSK/AES, and AP association.
6. **[End-to-End Verification & Disaster Recovery](docs/06-testing-and-disaster-recovery.md)** — Connectivity validation and TFTP configuration backups.

### Artifacts & Files
- **[`configs/`](configs/)** — Sanitized router and switch startup configuration exports.
- **[`packet-tracer/`](packet-tracer/)** — Completed Cisco Packet Tracer (`.pkt`) project file.
- **[`assets/screenshots/`](assets/screenshots/)** — Verification screenshots from CLI, WLC GUI, and client tests.

---

## Lessons Learned & Challenges Overcome

<!-- TODO: Add 2–3 real troubleshooting moments you experienced while building this lab! Recruiters LOVE seeing how you debugged real issues. Examples below (replace with your own): -->
- **[Placeholder — Replace with your experience]:** *Example: Resolved an LWAP-to-WLC discovery/association issue by verifying Layer 3 reachability and ensuring the WLC management interface and AP group settings matched the addressing plan.*
- **[Placeholder — Replace with your experience]:** *Example: Verified switchport security behavior after initially triggering a port shutdown during testing, then documented the recovery procedure (`shutdown` / `no shutdown`).*

---

## Author

**<!-- TODO: Your Full Name -->**
- **Role / Focus:** <!-- e.g., Aspiring Network Administrator / IT Support Specialist / Network Engineering Student -->
- **Education / Certifications:** <!-- e.g., A.A.S. in Network Systems Management (IST 260 Capstone) | CompTIA Network+ / CCNA (In Progress) -->
- **LinkedIn:** <!-- https://www.linkedin.com/in/your-profile -->
- **Email / Portfolio:** <!-- your.email@example.com | https://your-portfolio.com -->
