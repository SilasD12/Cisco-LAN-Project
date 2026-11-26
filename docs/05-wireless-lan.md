# 05 — Enterprise Wireless LAN (WLC & LWAP)

## Overview

Rather than deploying standalone autonomous access points, this network uses a centralized **Cisco Wireless LAN Controller (WLC)** paired with a **Lightweight Access Point (LWAP)**. This architecture mirrors enterprise wireless deployments, enabling centralized policy management, security enforcement, and seamless scalability.

---

## Wireless Configuration Parameters

| Parameter | Configured Value |
| :--- | :--- |
| **WLC Controller Name** | `TTCWireless` |
| **WLC Management IP** | `172.16.0.5 / 255.255.240.0` (Gateway: `172.16.0.1`) |
| **LWAP Static IP** | `172.16.0.6 / 255.255.240.0` |
| **WLAN SSID** | `TTC Secure` |
| **Authentication** | `WPA2-PSK` |
| **Encryption** | `AES` |
| **WLC Internal DHCP** | Disabled (delegated to Infrastructure Server at `172.16.0.3`) |
| **AP Groups** | Configured to associate LWAP with `TTCWireless` |

---

## Wireless Client Integration

Three wireless endpoints were joined to `TTC Secure` using WPA2-PSK/AES and verified to dynamically receive IPv4 leases from the centralized DHCP server (`172.16.0.101+`):
- **Tablet PC**
- **Smartphone**
- **Wireless Laptop**

---

## Verification Screenshots

### 1. WLC Wireless LAN & Security Profile
<!-- TODO: Screenshot of WLC -> Config -> Wireless LANs showing "TTC Secure" with WPA2-PSK/AES -->
![WLC Wireless LAN Configuration](../assets/screenshots/12a-wlc-wlan.png)

### 2. WLC AP Groups & LWAP Association
<!-- TODO: Screenshot of WLC -> Config -> AP Groups showing the associated LWAP -->
![WLC AP Groups Association](../assets/screenshots/12b-wlc-ap-groups.png)

### 3. Wireless Client DHCP Lease & Association
<!-- TODO: Screenshot of Laptop/Tablet/Smartphone showing connection to "TTC Secure" and DHCP-assigned IP in 172.16.0.101+ range -->
![Wireless Client DHCP Verification](../assets/screenshots/13-wireless-client-dhcp.png)
