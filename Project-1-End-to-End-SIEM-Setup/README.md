# Project 1: End-to-End SIEM Log Pipeline & SOC Monitoring Dashboard

## Overview
This project demonstrates an end-to-end Security Information and Event Management (SIEM) log collection, parsing, and visualization pipeline built in a VirtualBox home lab. A Windows endpoint generates granular host telemetry using **Sysmon** and forwards logs in real time via the **Splunk Universal Forwarder** to a centralized **Splunk Enterprise** SIEM server running on **Kali Linux**.

## Lab Architecture & Tools Used
* **Virtualization:** Oracle VirtualBox (Internal / NAT Network)
* **Endpoint (Monitored Target):** Windows 11 VM
  * **Sysmon (System Monitor):** Captures detailed process creation (`Event ID 1`) and network connection (`Event ID 3`) telemetry.
  * **Splunk Universal Forwarder:** Ships `Microsoft-Windows-Sysmon/Operational` logs over TCP port `9997` to the SIEM indexer.
* **SIEM Server (Analyst Workstation):** Kali Linux VM
  * **Splunk Enterprise:** Receives, indexes, searches, and visualizes forwarded endpoint logs.

## Implementation Steps
1. **Endpoint Telemetry Setup:** Installed Sysmon on the Windows VM to record deep process execution and outbound network events.
2. **Log Forwarding Configuration:** Installed the Splunk Universal Forwarder on Windows and configured it to forward Sysmon operational logs to the Kali Linux Splunk receiver on port `9997`.
3. **SIEM Ingestion & XML Field Extraction:** Verified real-time log ingestion in Splunk Enterprise and wrote custom SPL queries using regular expressions (`rex`) to extract `Image` and `DestinationIp` fields directly from raw Sysmon XML payloads.
4. **SOC Dashboard Creation:** Built the **SOC Home Lab Dashboard** with real-time panels tracking top executed processes and outbound network destinations.

## SPL Detection & Monitoring Queries

### 1. Top 10 Created Processes (Sysmon Event ID 1)
Extracts executable paths from process creation events and ranks the most frequently executed binaries:
```spl
index=* source="*Sysmon*" "<EventID>1</EventID>"
| rex "Name=\"Image\">(?<Image>[^<]+)<"
| stats count by Image
| sort -count
| head 10
