# Project 2: Network Port Scan & Brute-Force Attack Detection

## Overview
This project simulates active network reconnaissance and credential brute-force attacks from a **Kali Linux** attacker VM against a **Windows 11** target VM (`10.0.2.3`), captures the traffic on the wire using **Wireshark**, and investigates endpoint network telemetry inside **Splunk Enterprise**.

## Lab Architecture & Tools Used
* **Attacker Workstation:** Kali Linux VM
  * **Nmap:** Performs TCP SYN and service/port reconnaissance scans against target ports (`135, 139, 445, 3389`).
  * **Hydra:** Simulates an automated SMB (`port 445`) credential brute-force attack using the `fasttrack.txt` wordlist.
  * **Wireshark:** Captures live network packets on `eth0` and isolates traffic using display filters (`tcp or nbns or arp`).
* **Target Endpoint & SIEM:** Windows 11 VM (`10.0.2.3`) + Splunk Enterprise
  * **Sysmon (`Event ID 3`):** Records endpoint network connection activity (`Image`, `DestinationIp`, `DestinationPort`).
  * **Splunk Enterprise:** Correlates and aggregates network connection telemetry using custom SPL queries.

## Attack Simulation & Detection Workflow
1. **Reconnaissance & Brute-Force Simulation (Kali Linux):**
   ```bash
   sudo nmap -Pn -p 135,139,445,3389 10.0.2.3 && hydra -l Administrator -P /usr/share/wordlists/fasttrack.txt -t 4 -f smb://10.0.2.3
   ```

2. **Packet Capture & Filtering (Wireshark):**
   Captured live interface traffic on `eth0` during the scan and applied display filters (`tcp or nbns or arp`) to inspect network-level anomalies.

3. **SIEM Network Telemetry Detection (Splunk Enterprise):**
   Queried Sysmon `Event ID 3` logs in Splunk to audit process-to-IP/port connections on the Windows endpoint:
   ```spl
   index=* source="*Sysmon*" "<EventID>3</EventID>"
   | rex "Name='Image'>(?<Image>[^<]+)<"
   | rex "Name='DestinationIp'>(?<DestinationIp>[^<]+)<"
   | rex "Name='DestinationPort'>(?<DestinationPort>[^<]+)<"
   | stats count by Image, DestinationIp, DestinationPort
   | sort -count
   | head 15
   ```

## Proof of Work (Screenshots)

### 1. Nmap Reconnaissance & Hydra SMB Brute-Force Execution
![Nmap and Hydra Execution](Screenshots/01-nmap-hydra-execution.png)

### 2. Wireshark Live Packet Capture & Protocol Filtering
![Wireshark Capture](Screenshots/02-wireshark-packet-capture.png)

### 3. Splunk Sysmon Network Connection Detection (`Event ID 3`)
![Splunk Network Detection](Screenshots/03-splunk-network-detection.png)

## Key Takeaways & Defensive Mitigations
* **Observation:** Windows Defender Firewall actively filtered incoming scan probes on ports `135, 139, 445, 3389`, blocking unauthorized SMB brute-force connections before authentication could succeed.
* **Mitigation Recommendations:** Restrict SMB (`445`) and RDP (`3389`) exposure via host firewall rules, enforce strong account lockout policies against brute-force attempts, and alert on anomalous outbound/inbound network bursts in Splunk.
