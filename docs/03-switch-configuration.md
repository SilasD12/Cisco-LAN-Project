# 03 — Switch Administration & Layer 2 Security

## Overview

The Core Switch aggregates all internal LAN endpoints and infrastructure servers. In addition to baseline administrative hardening and SSHv2 management, Layer 2 port security was enforced on all active access ports, unused ports were administratively shut down, and the switch IOS image was upgraded via TFTP.

---

## Security & Hardening Controls Implemented

| Control | Configuration Detail | Security Purpose |
| :--- | :--- | :--- |
| **Management Interface** | SVI `172.16.0.2/20`, `ip default-gateway 172.16.0.1` | Enables Layer 3 remote administration across subnets |
| **SSHv2 Remote Access** | Domain `ttc.com`, 1024-bit RSA, `login local`, `transport input ssh` | Secures remote switch administration |
| **Session Controls** | Console & VTY `exec-timeout 15 0`, `logging synchronous` | Prevents idle session hijacking & keeps CLI output readable |
| **Syslog Timestamps** | `service timestamps log datetime msec` | Accurate event correlation with router/server logs |
| **Port Security** | Enabled on active access ports (`Fa0/1`, `Fa0/2`, `Fa0/4`–`Fa0/7`) | Mitigates MAC flooding and unauthorized device connections |
| **MAC Learning & Violation** | `maximum 1`, `mac-address sticky`, `violation shutdown` | Locks each access port to its authorized device; shuts down on violation |
| **Unused Port Hardening** | Administratively `shutdown` all unused switchports | Eliminates unauthorized physical plug-in vectors |
| **Firmware Maintenance** | Switch IOS upgraded to **IOS 15** via TFTP (`172.16.0.3`) | Ensures modern security features and firmware currency |

---

## Key Configuration Highlights

```ios
hostname S1
no ip domain-lookup
service password-encryption
service timestamps log datetime msec

enable secret <REDACTED>
username admin secret <REDACTED>
ip domain-name ttc.com
crypto key generate rsa modulus 1024
ip ssh version 2

interface vlan 1
 ip address 172.16.0.2 255.255.240.0
 no shutdown
ip default-gateway 172.16.0.1

! Active Access Ports (Port Security)
interface range fa0/1 - 2, fa0/4 - 7
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown

! Unused Ports Disabled
interface range fa0/3, fa0/8 - 24
 shutdown

line console 0
 password <REDACTED>
 login
 exec-timeout 15 0
 logging synchronous

line vty 0 15
 login local
 transport input ssh
 exec-timeout 15 0
```

---

## Verification

### 1. Port Security Status & Interface Summary
<!-- TODO: Screenshot of `show port-security` and `show ip interface brief` (showing active ports up and unused ports administratively down) -->
![Switch Port Security](../assets/screenshots/05-switch-port-security.png)

### 2. IOS 15 Upgrade & Version Verification
<!-- TODO: Screenshot of `show version` showing IOS 15 running on the switch -->
![Switch IOS Version](../assets/screenshots/06-switch-ios-version.png)
