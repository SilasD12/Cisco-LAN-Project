# 02 — Router Administration & Security Configuration

## Overview

The Company LAN Router serves as the default gateway for `172.16.0.0/20` and the WAN edge router connecting to the ISP. Before enabling production traffic, the router was hardened following Cisco IOS security best practices.

---

## Security & Hardening Controls Implemented

| Control | Configuration Detail | Security Purpose |
| :--- | :--- | :--- |
| **Hostname & Domain** | `hostname R1`, `ip domain-name ttc.com` | Device identification & SSH key generation |
| **Password Security** | `enable secret`, `service password-encryption` | Prevents plaintext credential exposure in running-config |
| **Disable DNS Lookups** | `no ip domain-lookup` | Prevents CLI mistypes from hanging on broadcast DNS lookups |
| **Legal Notice** | `banner motd` | Displays authorized-access warning prior to login |
| **Brute-Force Protection** | `login block-for 60 attempts 3 within 120` | Blocks login attempts for 60s after 3 failures in 120s |
| **RBAC Admin Account** | `username admin privilege 15 secret ...` | Enforces individual privileged administrative login |
| **SSHv2 Remote Access** | 1024-bit RSA key, `ip ssh version 2`, `transport input ssh` | Disables insecure Telnet; enforces encrypted remote management |
| **Session Timeouts** | Console: `20 min`, VTY: `10 min` | Automatically terminates idle administrative sessions |
| **Syslog Timestamps** | `service timestamps log datetime msec` | Ensures accurate forensic timestamps for system events |
| **Authenticated NTP** | Synced to `172.16.0.3` with NTP authentication enabled | Prevents clock spoofing and aligns logs across infrastructure |

---

## Key Configuration Highlights

> **Note:** Passwords shown below are redacted for portfolio publication. See [`configs/`](../configs/) for the full sanitized startup configuration.

```ios
hostname R1
no ip domain-lookup
service password-encryption
service timestamps log datetime msec

enable secret <REDACTED>
username admin privilege 15 secret <REDACTED>

ip domain-name ttc.com
crypto key generate rsa modulus 1024
ip ssh version 2

login block-for 60 attempts 3 within 120
banner motd #Authorized Access Only. All activity is monitored and logged.#

line console 0
 password <REDACTED>
 login
 exec-timeout 20 0

line vty 0 4
 login local
 transport input ssh
 exec-timeout 10 0

ntp authenticate
ntp authentication-key 1 md5 <REDACTED>
ntp trusted-key 1
ntp server 172.16.0.3 key 1
```

---

## Verification

### 1. Interface Status & Routing Table
<!-- TODO: Screenshot of `show ip interface brief` and `show ip route` on the router -->
![Router Interfaces and Routes](../assets/screenshots/02-router-interfaces-routes.png)

### 2. SSHv2 & Login Security Verification
<!-- TODO: Screenshot of `show ip ssh`, `show login`, and an active SSH session from a PC to 172.16.0.1 -->
![Router SSH and Login Security](../assets/screenshots/03-router-ssh-security.png)

### 3. Authenticated NTP Synchronization
<!-- TODO: Screenshot of `show ntp status`, `show ntp associations`, and `show clock` -->
![Router NTP Verification](../assets/screenshots/04-router-ntp-status.png)
