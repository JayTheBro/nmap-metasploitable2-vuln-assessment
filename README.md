# Nmap Vulnerability Assessment Lab (Kali Linux & Metasploitable2)

## Overview
Notes and scan logs from a vulnerability assessment lab I ran on an isolated VMware Workstation Host-Only network (`192.168.18.0/24`). From my Kali Linux VM (`192.168.18.129`), I enumerated open ports on a Metasploitable2 target (`192.168.18.128`), checked the exposed services for known CVEs, and mapped out fixes for each flaw.

## Lab Environment
- **Scanner VM:** Kali Linux 2026.3 (`192.168.18.129`) running Nmap 7.99
- **Target VM:** Metasploitable2 Linux (`192.168.18.128`)
- **Network Mode:** VMware Workstation Host-Only (private local virtual switch with no internet routing)

## Commands Executed
```bash
# Confirm connectivity across the Host-Only subnet
ping -c 4 192.168.18.128

# Scan all 65,535 TCP ports with version detection and default NSE scripts
sudo nmap -sS -sV -sC -p- -T4 192.168.18.128 -oN nmap_services.txt

# Check exposed services against NSE vulnerability scripts
sudo nmap -sV --script vuln -T4 192.168.18.128 -oN nmap_vulns.txt
