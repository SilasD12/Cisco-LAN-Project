# 04 — Infrastructure Server Services

## Overview

A dedicated Infrastructure Server (`172.16.0.3/20`, connected to `Fa0/1`) centralizes core IPv4 network services for the business. All unused server services were explicitly disabled to reduce the attack surface.

---

## Configured Services Summary

| Service | Status | Configuration Highlights |
| :--- | :--- | :--- |
| **DHCP (IPv4)** | Enabled | Pool for `172.16.0.0/20`; first 100 addresses (`172.16.0.1`–`172.16.0.100`) excluded for static devices; assigns Gateway `172.16.0.1` and DNS `172.16.0.3` |
| **DNS** | Enabled | Local A records configured for internal network hosts / web server resolution |
| **NTP** | Enabled | Time source for network devices with MD5 authentication enabled for router sync |
| **HTTP** | Enabled | Internal web page hosted and verified reachable from LAN clients via browser |
| **TFTP** | Enabled | Used for switch IOS 15 upgrade and router/switch startup-config backups |
| **Unused Services** | Disabled | DHCPv6, FTP, Email, IoT, etc. turned off to harden the server |

---

## Configured DNS Records

| Hostname | Record Type | IPv4 Address |
| :--- | :--- | :--- |
| `r1.ttc.com` | A Record | `172.16.0.1` |
| `s1.ttc.com` | A Record | `172.16.0.2` |
| `server.ttc.com` | A Record | `172.16.0.3` |
| `www.ttc.com` | A Record | `172.16.0.3` |
| `printer.ttc.com` | A Record | `172.16.0.4` |
| `wlc.ttc.com` | A Record | `172.16.0.5` |
| `lwap.ttc.com` | A Record | `172.16.0.6` |

---

## Verification Screenshots

### 1. DHCP Server Pool & Static Exclusions
<!-- TODO: Screenshot of Server -> Services -> DHCP showing pool starting at 172.16.0.101, mask 255.255.240.0, gateway 172.16.0.1, DNS 172.16.0.3 -->
![DHCP Service Configuration](../assets/screenshots/07-server-dhcp.png)

### 2. DNS Records & HTTP Web Service Test
<!-- TODO: Screenshot of Server -> Services -> DNS records AND a PC web browser loading the HTTP page via DNS name -->
![DNS Configuration](../assets/screenshots/08-server-dns.png)
![HTTP Browser Verification](../assets/screenshots/09-http-browser-test.png)

### 3. NTP Service & TFTP File Directory
<!-- TODO: Screenshot of Server -> Services -> NTP (showing authentication enabled) and TFTP (showing IOS image + backed up config files) -->
![NTP Service Configuration](../assets/screenshots/10-server-ntp.png)
![TFTP Service Directory](../assets/screenshots/11-server-tftp.png)
