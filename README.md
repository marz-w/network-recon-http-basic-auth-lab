# Network Reconnaissance & HTTP Basic Authentication Credential Exposure

A hands-on lab demonstrating network reconnaissance techniques against a Windows Server / Kali Linux environment, followed by a practical demonstration of how HTTP Basic Authentication over plaintext HTTP exposes user credentials to network sniffing.

**Author:** Martha  
Cybersecurity Enthusiast, Security+ student · Diploma in Cybersecurity  
IT Outsourcing Unit, iLabAfrica   
[GitHub](https://github.com/marz-w) · [LinkedIn](https://www.linkedin.com/in/YOUR-LINKEDIN-HANDLE)

## Environment

| Machine | Role | IP |
|---|---|---|
| Windows Server | IIS web server (target) | 192.168.100.26 |
| Kali Linux | Attacker / analysis host | 192.168.1.121 |

**Tools used:** `nmap`, `nslookup`, `dig`, `ping`, `tcpdump`, `Wireshark`, Windows IIS Manager

## Objectives

1. Perform basic network reconnaissance against a target host (live-host detection, port scanning, DNS resolution).
2. Reconfigure IIS authentication to force credential-based login over HTTP.
3. Capture and analyze network traffic to demonstrate that Basic Authentication without TLS transmits credentials in a recoverable form.
4. Document the finding and the underlying risk.

## Methodology

### 1. Host discovery and interface verification
Confirmed IP configuration on both machines: `ipconfig` on Windows Server (`192.168.100.26`) and `ifconfig` on Kali (`192.168.1.121`).

### 2. Port scanning
Ran `nmap` against the Windows Server to enumerate open ports and confirm the host was live and reachable.

### 3. DNS resolution — forward lookup
Used `nslookup` to resolve a public IP (`3.33.130.190`) and identify its FQDN, which resolved to an AWS Global Accelerator endpoint — illustrating how reverse/forward DNS lookups can reveal infrastructure providers behind an IP.

### 4. Connectivity verification
Used `ping` against `172.16.103.134` and confirmed bidirectional communication (48 packets captured), validating that both hosts could reach each other before proceeding.

### 5. DNS resolution — dig
Used `dig` to resolve the internal FQDN of the lab host, returning `debianGomycode.gomycode.com`.

### 6. IIS service verification
Confirmed IIS was running on the Windows Server via `curl -I` from Kali, expecting to see `Microsoft-IIS/10.0` in the response headers.

### 7. Forcing Basic Authentication
In IIS Manager, under the FTP/site authentication settings:
- **Disabled** Anonymous Authentication
- **Enabled** Basic Authentication
- Set ASP.NET Impersonation to enabled

This forces every client to send credentials with each request rather than browsing anonymously — the configuration change that creates the vulnerability demonstrated below.

### 8. Capturing traffic
Started a packet capture on the Kali interface targeting the Windows Server on port 80:

```bash
sudo tcpdump -vv dst windowsServer.gomycode.com and port www -w auth.txt
```

Reloaded the site in Firefox and attempted to log in with intentionally incorrect credentials (`admin` / `password`) several times to generate authentication traffic, then stopped the capture with `Ctrl+C`. 82 packets were captured.

Because Anonymous Authentication was disabled, the login attempt was rejected — as expected, since the credentials used were deliberately invalid.

### 9. Traffic analysis in Wireshark
Opened `auth.txt` in Wireshark and inspected the HTTP GET request associated with the login attempt. The `Authorization` header was visible and decodable, directly exposing the username and password that had been submitted.

## Finding

**HTTP Basic Authentication transmits credentials Base64-encoded, not encrypted.** Base64 is trivially reversible — it is an encoding scheme, not a cipher — so any party able to observe network traffic between the client and server (e.g. via ARP spoofing, a compromised switch, or a shared network segment) can recover login credentials in plaintext. This lab confirms that risk end-to-end: from enabling Basic Auth on IIS, to capturing the resulting traffic, to decoding the credentials from the capture.

## Remediation

- **Enforce HTTPS (TLS) on all authenticated endpoints.** Basic Authentication should never be served over plain HTTP — IIS should redirect HTTP to HTTPS or reject non-TLS connections outright for authenticated resources.
- **Prefer stronger authentication schemes** (e.g. Windows Integrated Authentication, OAuth/OIDC, or Kerberos) over Basic Authentication where possible.
- **Network segmentation** to limit which hosts can observe traffic to sensitive servers, reducing the population of would-be sniffers.
- **Disable Anonymous Authentication only in combination with TLS** — enabling Basic Auth without HTTPS, as done here for demonstration purposes, meaningfully worsens the security posture rather than improving it.

## Skills demonstrated

`nmap` · `nslookup` / `dig` (DNS enumeration) · `tcpdump` (packet capture) · `Wireshark` (traffic analysis) · IIS authentication configuration · HTTP protocol security · credential exposure analysis

---

*Lab completed as part of network security coursework training in a Kali Linux + Windows Server sandbox environment.*
