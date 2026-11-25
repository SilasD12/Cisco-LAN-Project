# 01 — Network Design & IPv4 Addressing

## Design Goals

The objective of this phase was to establish a scalable Layer 1–3 foundation for a small business office supporting both wired and wireless users, shared infrastructure services, and external internet access via an ISP serial link.

---

## Subnetting Architecture

### Internal LAN (`172.16.0.0/20`)
- **Network ID:** `172.16.0.0`
- **Subnet Mask:** `255.255.240.0` (`/20`)
- **Usable Host Range:** `172.16.0.1` – `172.16.15.254` (4,094 usable hosts)
- **Broadcast Address:** `172.16.15.255`
- **Address Allocation Strategy:**
  - `172.16.0.1` – `172.16.0.100`: **Reserved Static Range** (excluded from DHCP) for routers, switches, servers, printers, WLC, and access points.
  - `172.16.0.101` – `172.16.15.254`: **Dynamic DHCP Pool** for wired PCs and wireless endpoints.

### WAN Point-to-Point Link (`13.13.13.0/30`)
- **Network ID:** `13.13.13.0`
- **Subnet Mask:** `255.255.255.252` (`/30`)
- **Usable Hosts:** 2 (`13.13.13.1` and `13.13.13.2`) — optimal point-to-point subnet sizing to conserve public IPv4 space.
- **External Test Targets:** ISP Router (`209.165.200.1/30`), ISP Connected Device (`209.165.200.2/30`), Google Public DNS (`8.8.8.8`).

---

## Complete Addressing & Port Allocation Table

| Device | Device Role | Switch / Router Interface | IPv4 Address | Subnet Mask | Default Gateway | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Company LAN Router** | Default Gateway / WAN Edge | `G0/1` | `172.16.0.1` | `255.255.240.0` | N/A | Internal LAN gateway |
| **ISP Network Link** | WAN Serial Interface | `S0/0/0` | `13.13.13.2` | `255.255.255.252` | N/A | Point-to-point to ISP |
| **Core Switch** | Layer 2 Access / Distribution | `G0/1` (Uplink / SVI) | `172.16.0.2` | `255.255.240.0` | `172.16.0.1` | Remote SSH management |
| **Infrastructure Server** | DHCP, DNS, NTP, HTTP, TFTP | `Fa0/1` | `172.16.0.3` | `255.255.240.0` | `172.16.0.1` | Core services host |
| **Network Printer** | Shared Office Peripheral | `Fa0/2` | `172.16.0.4` | `255.255.240.0` | `172.16.0.1` | Static IP for print queues |
| **Wireless LAN Controller** | Centralized WLAN Mgmt | `G0/2` | `172.16.0.5` | `255.255.240.0` | `172.16.0.1` | Hostname: `TTCWireless` |
| **Lightweight AP (LWAP)** | Wireless Access Point | `Fa0/4` | `172.16.0.6` | `255.255.240.0` | `172.16.0.1` | Managed by WLC |
| **PC-A** | Wired Workstation | `Fa0/5` | Via DHCP | `255.255.240.0` | `172.16.0.1` | Dynamic lease |
| **PC-B** | Wired Workstation | `Fa0/6` | Via DHCP | `255.255.240.0` | `172.16.0.1` | Dynamic lease |
| **PC-C** | Wired Workstation | `Fa0/7` | Via DHCP | `255.255.240.0` | `172.16.0.1` | Dynamic lease |
| **Tablet PC** | Wireless Client | Wireless NIC | Via DHCP | `255.255.240.0` | `172.16.0.1` | SSID: `TTC Secure` |
| **Smartphone** | Wireless Client | Wireless NIC | Via DHCP | `255.255.240.0` | `172.16.0.1` | SSID: `TTC Secure` |
| **Wireless Laptop** | Wireless Client | Wireless NIC | Via DHCP | `255.255.240.0` | `172.16.0.1` | SSID: `TTC Secure` |

---

## Physical Cabling Verification

- **Copper Straight-Through Ethernet:** Switch to Router (`G0/1`), Server (`Fa0/1`), Printer (`Fa0/2`), WLC (`G0/2`), LWAP (`Fa0/4`), and Workstations (`Fa0/5`–`Fa0/7`).
- **Serial DCE/DTE Cable:** Company LAN Router `S0/0/0` to ISP Router.

### Verification Screenshot
<!-- TODO: Add screenshot of full Packet Tracer topology with green link lights and port labels visible -->
![Topology Overview](../assets/screenshots/01-topology-overview.png)
