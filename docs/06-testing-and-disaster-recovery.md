# 06 — End-to-End Verification & Disaster Recovery

## Connectivity Test Matrix

All wired and wireless endpoints were validated across local LAN services, default gateway routing, and external WAN/ISP targets.

| Source Device | Destination | Target IP / Host | Method | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC-A (Wired)** | Infrastructure Server | `172.16.0.3` | `ping` / HTTP | Reachable + Web page loads | Pass |
| **PC-A (Wired)** | Router / Switch Mgmt | `172.16.0.1` / `172.16.0.2` | `ssh -l admin` | Encrypted SSHv2 login succeeds | Pass |
| **PC-A / PC-B / PC-C** | ISP Connected Device | `209.165.200.2` | `ping` | 0% packet loss | Pass |
| **PC-A / PC-B / PC-C** | Google Public DNS | `8.8.8.8` | `ping` | 0% packet loss | Pass |
| **Wireless Laptop** | ISP Connected Device | `209.165.200.2` | `ping` | 0% packet loss (via DHCP lease) | Pass |
| **Smartphone / Tablet** | Google Public DNS | `8.8.8.8` | `ping` | 0% packet loss (via DHCP lease) | Pass |

---

## Disaster Recovery: Configuration Backups to TFTP

To ensure rapid recovery in the event of hardware failure or misconfiguration, both the router and switch `startup-config` files were backed up to the TFTP Server (`172.16.0.3`):

```ios
! Executed on Company LAN Router
copy startup-config tftp:
Address or name of remote host []? 172.16.0.3
Destination filename [...]? <LastNameFirstInitial>_R1config.txt

! Executed on Core Switch
copy startup-config tftp:
Address or name of remote host []? 172.16.0.3
Destination filename [...]? <LastNameFirstInitial>_S1config.txt
```

---

## Verification Screenshots

### 1. Wired Client DHCP & External WAN Ping (`209.165.200.2` & `8.8.8.8`)
<!-- TODO: Screenshot of PC-A Command Prompt running `ipconfig`, `ping 209.165.200.2`, and `ping 8.8.8.8` -->
![Wired End-to-End Connectivity](../assets/screenshots/14-wired-wan-ping.png)

### 2. Wireless Client External WAN Ping
<!-- TODO: Screenshot of Wireless Laptop or Tablet Command Prompt running `ipconfig` and `ping 209.165.200.2` / `ping 8.8.8.8` -->
![Wireless End-to-End Connectivity](../assets/screenshots/15-wireless-wan-ping.png)

### 3. Startup-Config Backup to TFTP Server
<!-- TODO: Screenshot of `copy startup-config tftp:` succeeding on Router and/or Switch -->
![TFTP Configuration Backup](../assets/screenshots/16-tftp-config-backup.png)
