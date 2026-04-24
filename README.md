# CodeAlpha_NetworkIntrusionDetection

# Network Intrusion Detection System 🛡️
**CodeAlpha Cybersecurity Internship — Task 4**

## Overview
Set up a Network Intrusion Detection System (NIDS) using **Snort 3** on Kali Linux 
to detect and alert on suspicious network activity in real time.

## Tools Used
- Snort 3 (IDS Engine)
- Kali Linux 2025.4
- VMware Workstation
- Windows 10 (attack machine)

## What I Did
1. Installed and configured Snort 3 on Kali Linux
2. Wrote a custom ICMP detection rule in `local.rules`
3. Monitored live network traffic on `eth0`
4. Tested by sending ICMP ping packets from Windows
5. Successfully captured and alerted on all 10 packets in real time

## Custom Rule
alert icmp any any -> any any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)

## Results
Snort successfully detected all ICMP packets and generated alerts:
[**] [1:1000001:1] "ICMP Ping Detected" [**]
[Priority: 0] {ICMP} 192.168.110.1 → 192.168.110.129

## How to Run
1. Install Snort 3 on Kali Linux
2. Add the custom rule to `/etc/snort/rules/local.rules`
3. Run: `sudo snort -c /etc/snort/snort.conf -i eth0`
4. Monitor alerts: `sudo tail -f /var/log/snort/alert_fast.txt`
