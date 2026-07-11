# 🛡️ Network Security Checkpoint: Reconnaissance & HTTP Basic Auth Credential Exposure

![Status](https://img.shields.io/badge/status-completed-brightgreen)
![Category](https://img.shields.io/badge/category-Network%20Security-blue)
![Tool](https://img.shields.io/badge/tool-Wireshark%20%7C%20tcpdump%20%7C%20nmap-orange)
![Platform](https://img.shields.io/badge/platform-Kali%20Linux%20%2F%20Windows%20Server-red)
![License](https://img.shields.io/badge/license-MIT-lightgrey)
![Made By](https://img.shields.io/badge/made%20by-Martha%20Wambui-purple)

A hands-on cybersecurity checkpoint demonstrating network reconnaissance against a Windows Server / Kali Linux environment, followed by a practical demonstration of how **HTTP Basic Authentication over plaintext HTTP** exposes user credentials to network sniffing.

---

## 📖 Project Overview

This project documents a guided network security exercise across two virtual machines — a Windows Server running IIS and a Kali Linux attacker/analysis host. The goal was to build practical, hands-on understanding of core reconnaissance techniques (host discovery, port scanning, DNS enumeration), then demonstrate — end-to-end — why serving authentication over plain HTTP is a real security risk, not just a theoretical one.

**Exercises completed:**
1. **Network reconnaissance** — host discovery, port scanning (`nmap`), and DNS enumeration (`nslookup`, `dig`) against lab targets.
2. **HTTP Basic Authentication credential exposure** — reconfiguring IIS to force Basic Auth over HTTP, capturing the resulting traffic with `tcpdump`, and decoding the exposed credentials in Wireshark.

> ⚠️ **Ethical note:** All testing was performed exclusively within a private, sandboxed Kali Linux + Windows Server lab environment built for security training. None of the techniques described here were used against real or unauthorized systems.

---

## 🧰 Tech Stack

| Tool / Platform | Purpose |
|---|---|
| **Kali Linux** | Attacker / analysis host — recon tools and packet capture |
| **Windows Server (IIS)** | Target host — web server and authentication configuration |
| **nmap** | Port scanning and live-host detection |
| **nslookup / dig** | Forward and internal DNS resolution (FQDN lookups) |
| **tcpdump** | Command-line packet capture on the Kali interface |
| **Wireshark** | GUI traffic analysis and HTTP header decoding |
| **IIS Manager** | Configuring Anonymous vs. Basic Authentication |

---

## ✨ Features

- ✅ Step-by-step walkthrough of core recon techniques: host discovery, port scanning, and DNS enumeration
- ✅ Demonstrates both **forward DNS lookup** (`nslookup` on a public IP) and **internal FQDN resolution** (`dig`)
- ✅ Shows how to reconfigure IIS authentication (disable Anonymous, enable Basic Auth) to reproduce a real-world misconfiguration
- ✅ Captures live traffic with `tcpdump` and analyzes it in Wireshark to recover credentials from an HTTP `Authorization` header
- ✅ Explains *why* Basic Authentication over HTTP is insecure at a technical level (Base64 ≠ encryption), not just *how* to capture it
- ✅ Includes remediation / defensive recommendations for developers and sysadmins
- ✅ Screenshot-backed evidence for every step (see [Project Structure](#-project-structure))

---

## ✅ Prerequisites

To reproduce this checkpoint, you'll need:

- A **Windows Server** VM with IIS installed and running
- A **Kali Linux** VM on the same network segment as the Windows Server
- Basic familiarity with command-line networking tools (`ipconfig`/`ifconfig`, `ping`)
- Basic understanding of DNS (A records, FQDNs)
- **Wireshark** installed on Kali (usually preinstalled)
- Basic understanding of HTTP headers and authentication schemes — helpful but not required

## ⚙️ Installation / Setup

1. **Set up the lab environment**
   - Spin up a Windows Server VM with the IIS role installed
   - Spin up a Kali Linux VM on the same virtual network
   - Confirm both machines can reach each other (`ping`)

2. **Verify network configuration**
   - Windows Server: `ipconfig`
   - Kali Linux: `ifconfig`

3. **Install/confirm tools on Kali**
   - `nmap`, `nslookup`/`dig`, `tcpdump`, and Wireshark are preinstalled on most Kali images
   - If any are missing: `sudo apt install nmap dnsutils tcpdump wireshark`

4. **Confirm IIS is running on Windows Server**
   - Open **Server Manager → IIS** to confirm the service is active

---

## 🚀 Usage Guide

### Part 1 — Network Reconnaissance

**Step 1: Confirm IP configuration on both machines**
```bash
# Windows Server
ipconfig

# Kali Linux
ifconfig
```

**Step 2: Scan the target with nmap**
```bash
nmap 192.168.100.26
```
Confirms the host is live and enumerates open ports.

**Step 3: Resolve a public IP's FQDN**
```bash
nslookup 3.33.130.190
```
Reveals the domain associated with the IP (in this lab, an AWS Global Accelerator endpoint) — showing how DNS lookups can expose infrastructure providers behind an IP address.

**Step 4: Verify connectivity to a target host**
```bash
ping 172.16.103.134
```
Confirms bidirectional communication between hosts before further testing.

**Step 5: Resolve the internal FQDN with dig**
```bash
dig debianGomycode.gomycode.com
```

**Step 6: Confirm the web server and its banner**
```bash
curl -I windowsServer.gomycode.com
```
Expected response includes `Microsoft-IIS/10.0` in the headers.

---

### Part 2 — HTTP Basic Authentication Credential Exposure

**Step 1: Force Basic Authentication on IIS**
- Open **IIS Manager → Authentication**
- **Disable** Anonymous Authentication
- **Enable** Basic Authentication
- Set ASP.NET Impersonation to enabled

**Step 2: Start a packet capture on Kali**
```bash
sudo tcpdump -vv dst windowsServer.gomycode.com and port www -w auth.txt
```

**Step 3: Trigger authentication traffic**
- Reload the target site in Firefox on Kali
- Attempt to log in with intentionally incorrect credentials (`admin` / `password`) several times
- Stop the capture with `Ctrl+C`

**Step 4: Analyze the capture in Wireshark**
```bash
wireshark auth.txt
```
- Locate the HTTP `GET` request tied to the login attempt
- Expand the `Authorization` header
- Decode the Base64 value to reveal the plaintext username and password

---

## 📁 Project Structure

```
network-recon-http-basic-auth-lab/
│
├── README.md                     # This file
├── payloads.md                   # Quick-reference commands used in this lab
│
└── screenshots/                  # Screenshot evidence referenced in the write-up
    ├── 01-windows-ipconfig.png       # IP configuration on Windows Server
    ├── 02-kali-ifconfig.png          # IP configuration on Kali Linux
    ├── 03-nmap-scan.png              # nmap scan results
    ├── 04-nslookup-fqdn.png          # nslookup FQDN resolution
    ├── 05-ping-verification.png      # ping connectivity check
    ├── 06-dig-fqdn.png               # dig internal FQDN resolution
    ├── 07-iis-running.png            # IIS confirmed running
    ├── 08-iis-auth-config.png        # Basic Auth enabled / Anonymous disabled
    ├── 09-tcpdump-capture.png        # tcpdump capture in progress
    ├── 10-failed-login-error.png     # Login rejected (invalid credentials)
    └── 11-wireshark-credentials.png  # Decoded credentials in Wireshark
```

---

## ⚙️ Configuration Options

| Setting | Where | Notes |
|---|---|---|
| **Authentication mode** | IIS Manager → Authentication | Anonymous must be **disabled** and Basic **enabled** to reproduce the vulnerability |
| **Capture filter** | `tcpdump` command | Adjust `dst` and `port` to match your own lab's target hostname/IP |
| **Target FQDNs/IPs** | Throughout | Replace with your own lab's addresses — these are specific to this sandbox environment and won't resolve outside it |

---

## 🔧 Troubleshooting

| Issue | Likely Cause | Fix |
|---|---|---|
| `nmap` shows host as down | Firewall blocking ICMP/ping probes | Add `-Pn` to skip host discovery: `nmap -Pn 192.168.100.26` |
| `nslookup`/`dig` returns no answer | Wrong DNS server configured, or no internet/lab DNS reachable | Confirm `/etc/resolv.conf` on Kali points to a working resolver |
| `tcpdump` captures 0 packets | Filter doesn't match actual traffic, or wrong interface | Drop the `dst`/`port` filter temporarily to confirm traffic is flowing, then narrow it back down |
| Login doesn't get rejected / Basic Auth prompt never appears | Anonymous Authentication still enabled | Re-check IIS Authentication settings — Anonymous must be disabled for Basic Auth to be enforced |
| Can't find the `Authorization` header in Wireshark | Filtering on the wrong protocol, or capture missed the request | Apply the `http` display filter in Wireshark and look for the `GET` request tied to the login attempt |

---

## 🤝 Contributing

This is a personal learning checkpoint, but suggestions are welcome:

1. Fork the repository
2. Create a feature branch (`git checkout -b improvement/your-idea`)
3. Commit your changes with clear messages
4. Open a Pull Request describing the improvement (e.g. clearer explanations, additional recon steps, better remediation notes)

If you spot an error or have a suggestion, feel free to open an issue instead.

---

## 🛠️ Remediation / Defensive Takeaways

**Against HTTP Basic Auth credential exposure:**
- **Enforce HTTPS (TLS)** on all authenticated endpoints — Basic Authentication should never be served over plain HTTP
- **Prefer stronger authentication schemes** (Windows Integrated Authentication, OAuth/OIDC, Kerberos) over Basic Auth where possible
- **Segment networks** to limit which hosts can observe traffic to sensitive servers
- Remember that **Base64 is encoding, not encryption** — anything sent Basic-Auth-style over HTTP is effectively sent in the clear

**General recon hygiene:**
- Rate-limit or monitor for scanning activity (`nmap` sweeps) on production networks
- Restrict DNS zone information exposure where not needed publicly

---

## 📄 License

This project is licensed under the **MIT License** — feel free to reference or adapt it for your own learning purposes, with attribution.

---

## 📬 Contact

**Martha Wambui**
📧 Email: [marthamichellewambui@gmail.com](mailto:marthamichellewambui@gmail.com)
🔗 LinkedIn: [linkedin.com/in/martha-wambui-4293873b5](https://www.linkedin.com/in/martha-wambui-4293873b5/)
🔗 GitHub: [github.com/marz-w](https://github.com/marz-w)

---

*This project was completed as a networking checkpoint exercise in a private Kali Linux + Windows Server sandbox environment — no unauthorized systems were accessed.*