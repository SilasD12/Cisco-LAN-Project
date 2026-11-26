# Screenshot & Portfolio Completion Checklist

Use this checklist to drop your Packet Tracer evidence into the repository. Every filename below is already linked in `README.md` and `docs/01`–`06` — once you save the images with these exact names in `assets/screenshots/`, the entire portfolio will render cleanly on GitHub.

> **Tip before publishing:** Once you finish checking everything off, you can delete this file (`docs/SCREENSHOT-CHECKLIST.md`) so recruiters only see the polished engineering docs.

---

## 1. Screenshots to Capture (`assets/screenshots/`)

Save all screenshots as `.png` files in [`assets/screenshots/`](../assets/screenshots/):

| # | Filename | Where to Capture in Packet Tracer | What to Show / Commands to Run |
| :--- | :--- | :--- | :--- |
| 1 | `01-topology-overview.png` | Main Workspace | Full topology with all green link lights, wireless association waves visible, and port labels enabled (`Options → Preferences → Always Show Port Labels`). |
| 2 | `02-router-interfaces-routes.png` | Company LAN Router CLI | `show ip interface brief` and `show ip route` |
| 3 | `03-router-ssh-security.png` | Router CLI + PC Command Prompt | `show ip ssh`, `show login`, plus a successful `ssh -l admin 172.16.0.1` session from a PC (showing your MOTD banner!). |
| 4 | `04-router-ntp-status.png` | Company LAN Router CLI | `show ntp status`, `show ntp associations`, and `show clock` |
| 5 | `05-switch-port-security.png` | Core Switch CLI | `show port-security` and `show ip interface brief` (showing active ports `up/up` and unused ports `administratively down`). |
| 6 | `06-switch-ios-version.png` | Core Switch CLI | `show version` (highlight the upgraded IOS 15 image version). |
| 7 | `07-server-dhcp.png` | Server → Services → DHCP | Pool configured for `172.16.0.0/20` starting at `172.16.0.101` (first 100 IPs excluded), Gateway `172.16.0.1`, DNS `172.16.0.3`. |
| 8 | `08-server-dns.png` | Server → Services → DNS | Configured A records on the DNS server. |
| 9 | `09-http-browser-test.png` | PC-A → Desktop → Web Browser | Successfully loading the internal HTTP server page using its DNS hostname or `172.16.0.3`. |
| 10 | `10-server-ntp.png` | Server → Services → NTP | NTP service enabled with authentication configured. |
| 11 | `11-server-tftp.png` | Server → Services → TFTP | File list showing the IOS 15 image and your backed-up router & switch config files. |
| 12a | `12a-wlc-wlan.png` | WLC → **Config** → **Wireless LANs** | Wireless LAN `TTC Secure` configured with WPA2-PSK and AES encryption. |
| 12b | `12b-wlc-ap-groups.png` | WLC → **Config** → **AP Groups** | AP Group showing the LWAP associated with `TTCWireless`. |
| 13 | `13-wireless-client-dhcp.png` | Wireless Laptop / Tablet / Smartphone | Wireless tab showing association to `TTC Secure` + IP Config showing DHCP address in `172.16.0.101+` range. |
| 14 | `14-wired-wan-ping.png` | PC-A → Command Prompt | `ipconfig`, `ping 209.165.200.2`, and `ping 8.8.8.8` (0% loss). |
| 15 | `15-wireless-wan-ping.png` | Wireless Laptop → Command Prompt | `ipconfig`, `ping 209.165.200.2`, and `ping 8.8.8.8` (0% loss). |
| 16 | `16-tftp-config-backup.png` | Router and/or Switch CLI | Output of `copy startup-config tftp:` succeeding to `172.16.0.3`. |

---

## 2. Files to Export & Add

- [ ] **Packet Tracer File:** Drop your completed `.pkt` file into [`packet-tracer/`](../packet-tracer/) (e.g., `small-business-lan.pkt`).
- [ ] **Router & Switch Configs:** Copy your `show running-config` or TFTP backup `.txt` files into [`configs/`](../configs/) as `router-startup-config.txt` and `switch-startup-config.txt`.
  - *Tip:* Even though these are lab passwords (`cisco`, `class`), sanitizing or noting that they are lab-only credentials shows good security hygiene.

---

## 3. Personal Details to Fill In

Update the `<!-- TODO: ... -->` placeholders in the repository:
- [ ] **`README.md` (Top Topology Image):** Uncomment `![Packet Tracer Network Topology](assets/screenshots/01-topology-overview.png)` once saved.
- [ ] **`README.md` (Status Badge):** Change `Lab Complete | Documenting` to `Complete` once screenshots are added.
- [ ] **`README.md` (Lessons Learned):** Replace the 2 placeholder bullets with 2–3 real issues you debugged during the lab (recruiters love seeing troubleshooting stories).
- [ ] **`README.md` (Author Section):** Add your full name, target IT role, education/certifications (e.g., Network+, CCNA, degree program), LinkedIn URL, and contact email/portfolio.
- [x] **`docs/02-router-configuration.md` & `docs/03-switch-configuration.md`:** Hostnames updated to `R1` and `S1`.
- [ ] **`docs/04-server-services.md`:** Optionally list the exact DNS hostnames you created (e.g., `www.ttc.com`).
