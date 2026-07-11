# Commands Reference

Quick-reference list of commands used in this repo's lab. See `README.md` for full context, steps, and explanations.

## Network Reconnaissance

**Check IP configuration**
```
# Windows Server
ipconfig

# Kali Linux
ifconfig
```

**Scan a target host with nmap**
```
nmap 192.168.100.26
```

**Forward DNS lookup on a public IP**
```
nslookup 3.33.130.190
```

**Verify connectivity to a host**
```
ping 172.16.103.134
```

**Resolve an internal FQDN**
```
dig debianGomycode.gomycode.com
```

**Confirm web server banner**
```
curl -I windowsServer.gomycode.com
```

---

## HTTP Basic Authentication Credential Exposure

**Capture traffic to/from the target on port 80**
```
sudo tcpdump -vv dst windowsServer.gomycode.com and port www -w auth.txt
```

**Open the capture in Wireshark**
```
wireshark auth.txt
```

**Test credentials used to trigger the capture (intentionally invalid)**
```
Username: admin
Password: password
```
