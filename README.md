# BTLO – Web Shell Attack | Network Traffic Analysis

## Project Overview
This project documents a network traffic investigation based on the Network Analysis – Web Shell challenge from Blue Team Labs Online (BTLO).

The investigation involved analysing PCAP traffic using Wireshark to identify suspicious network activity, web-shell deployment, command execution and attempted reverse-shell communication.

## Tools Used
- Wireshark
- TCP/IP and HTTP analysis
- MITRE ATT&CK Framework

## Investigation Highlights
- Identified TCP SYN port scanning activity.
- Analysed HTTP requests and web application interactions.
- Identified the PHP web-shell upload mechanism.
- Investigated command execution through the `cmd` parameter.
- Identified attempted Python reverse-shell communication.
- Documented Indicators of Compromise (IOCs).
- Mapped observed activities to MITRE ATT&CK techniques.
- Identified potential SOC detection opportunities.

## Key Findings

| Indicator | Finding |
|---|---|
| Attacker IP | 10.251.96.4 |
| Victim IP | 10.251.96.5 |
| Scanned Ports | 1–1024 |
| Web Service | TCP/80 |
| Web Shell | Dbfunctions.php |
| Reverse Shell Port | 4422 |
| First Identified Command | id |

## Skills Demonstrated
- Network Traffic Analysis
- PCAP Investigation
- Wireshark
- Web Shell Detection
- IOC Identification
- MITRE ATT&CK Mapping
- SOC Investigation Documentation

## Report
The complete investigation report is available in the `Report` directory.

## Disclaimer
This project was completed for educational and defensive cybersecurity learning purposes using a BTLO lab challenge. The findings are based on the supplied challenge evidence.
