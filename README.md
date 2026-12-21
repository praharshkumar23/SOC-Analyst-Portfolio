# SOC Analyst Portfolio

**Praharsh Kumar**  
[GitHub profile](https://github.com/praharshkumar23)  
**Focus:** SOC Operations · SIEM · Threat Detection · Incident Response · Windows Security · Active Directory / IAM

This repository documents hands-on security monitoring and investigation work completed in a controlled home lab. It is intended to demonstrate how I approach alerts: validate the signal, examine supporting telemetry, build a timeline, assess impact, and state clearly what the evidence does—and does not—prove.

> **Portfolio scope:** The projects are lab investigations and detection exercises, not claims of production incident-response experience. Test activity was performed against systems in my own lab. Each project records its own environment and evidence; IP addresses and interface names can differ between investigations as the virtual network configuration changed.

## At a glance

- **11 documented investigations** across Linux, Windows, network monitoring, phishing simulation, threat intelligence, and Active Directory.
- **Primary SIEM:** Wazuh 4.14.11.
- **Network detection:** Suricata 7.0.3, Wireshark, and custom signatures.
- **Endpoint telemetry:** Sysmon, Windows Security logs, PowerShell Script Block Logging, and Linux authentication logs.
- **Lab platform:** Oracle VirtualBox with Ubuntu, Kali Linux, Windows 11, and Windows Server 2025.

## Investigation workflow

The projects use a repeatable analyst workflow:

1. Generate or observe a controlled security event.
2. Confirm that the expected telemetry is collected.
3. Review the SIEM alert and the underlying event or packet evidence.
4. Identify affected systems, accounts, processes, network indicators, and timestamps.
5. Correlate events and reconstruct the available timeline.
6. Map relevant behaviour to MITRE ATT&CK where appropriate.
7. Record an evidence-based disposition, limitations, and recommended next steps.

I distinguish a detection from a confirmed compromise. For example, a failed login, a suspicious HTTP request, or a privileged-group alert can be a valid detection without proving that an account or system was compromised.

## Lab environment

| Component | Technology / role |
|---|---|
| SIEM | Wazuh 4.14.11 |
| Event search and storage | Wazuh Indexer |
| Visualisation | Wazuh Dashboard |
| Linux systems | Ubuntu 24.04.5 LTS and Kali Linux |
| Windows systems | Windows 11 and Windows Server 2025 |
| Endpoint telemetry | Wazuh Agent, Sysmon, Windows Security and PowerShell logs |
| Network monitoring | Suricata 7.0.3 and Wireshark |
| Virtualisation | Oracle VirtualBox |

### High-level data flow

```text
Linux / Windows endpoints                 Kali test workstation
  - Linux auth logs                        - Controlled test activity
  - Windows Security / Sysmon              - Network scan / HTTP tests
  - PowerShell Operational logs                         |
             |                                          |
             +--------------- telemetry ---------------+
                                |
                         Wazuh / Suricata
                                |
                         EVE JSON / alerts
                                |
                         Wazuh Indexer
                                |
                         Wazuh Dashboard
```

The exact topology, monitored interface, host addresses, and log sources are documented separately in each investigation. Do not assume that an interface or IP address from one project applies to another project or to the current lab configuration.

## Investigations

| # | Investigation | What it demonstrates | Evidence / detection focus |
|---:|---|---|---|
| 01 | [SSH Brute-Force Detection](01-ssh-bruteforce-detection/README.md) | Linux authentication monitoring, event correlation, and timeline reconstruction | Wazuh Rules 5760 and 5715; `/var/log/auth.log` |
| 02 | [Privileged Activity and Failed Sudo Authentication](02-privilege-escalation/README.md) | Sudo monitoring and failed privileged authentication analysis | Wazuh Rules 5402, 5503, and 5404 |
| 03 | [File Integrity Monitoring](03-file-integrity-monitoring/README.md) | Detection of file creation, modification, and deletion | Wazuh FIM; Rules 550, 554, and 553 |
| 04 | [Network Security Monitoring](04-network-security-monitoring/README.md) | Packet analysis, TCP SYN scan detection, and SIEM integration | Wireshark, Suricata SID 1000001, Wazuh Rule 86601 |
| 05 | [Suricata HTTP Path Traversal Detection](05-suricata-ids/README.md) | Custom HTTP inspection rule and positive / negative testing | Suricata SID 1000002; Wazuh Rule 86601 |
| 06 | [Windows Sysmon Detection Engineering](06-windows-sysmon-detection/README.md) | Process-creation telemetry and custom Wazuh rule validation | Sysmon Event ID 1; Wazuh Rule 100100 |
| 07 | [GoPhish Phishing Detection](07-gophish-phishing-detection/README.md) | Controlled phishing simulation monitoring and email-event analysis | GoPhish, Mailpit, Wazuh Rules 100201 and 100202 |
| 08 | [Threat Intelligence and IOC Hunting](08-threat-intelligence-ioc-hunting/README.md) | IOC list creation, matching, and alert investigation | Controlled test IOC; Wazuh Rule 100301 |
| 09 | [Windows Security Event Monitoring](09-windows-security-event-monitoring/README.md) | Account lifecycle monitoring and Windows event analysis | Event IDs 4720, 4725, and 4726 |
| 10 | [Windows Incident Response and Forensics](10-windows-incident-response-forensics/README.md) | PowerShell logging, endpoint telemetry validation, and timeline analysis | Sysmon Event ID 1; PowerShell Event ID 4104; Wazuh Rule 92027 |
| 11 | [Active Directory Security Monitoring](11-active-directory-security-monitoring/README.md) | Identity lifecycle, group membership auditing, and privileged-group monitoring | Event IDs 4720, 4722, 4738, 4726, 4728, and 4729; Rule 100501 |

## Selected technical skills

**SOC operations and investigation**
- Alert triage, event validation, evidence review, and incident disposition.
- Log analysis, event correlation, and timeline reconstruction.
- MITRE ATT&CK mapping and analyst response recommendations.

**SIEM and detection engineering**
- Wazuh monitoring, agent telemetry, alert investigation, and dashboard searches.
- Custom Wazuh rules and JSON event ingestion.
- Suricata signatures, EVE JSON analysis, and network alert validation.

**Endpoint and identity security**
- Linux authentication and sudo activity analysis.
- Windows Security logs, Sysmon process creation, and PowerShell Script Block Logging.
- Active Directory users, OUs, security groups, account auditing, and privileged-group monitoring.
- File Integrity Monitoring and IOC matching.

**Network and email security**
- Wireshark packet analysis and TCP scan interpretation.
- HTTP request inspection and path-traversal pattern detection.
- Controlled phishing simulation monitoring with GoPhish and Mailpit.

## How to review a project

Each investigation README contains the relevant lab setup, test method, detection logic, observed results, analyst assessment, limitations, and screenshot evidence where available. Start with Projects 01, 04, 05, 10, and 11 for a representative view of authentication triage, network monitoring, detection engineering, Windows telemetry, and identity security.

## Current scope and next steps

This is an evolving learning portfolio. Further work will extend the existing foundations into DNS-focused threat hunting, cloud audit-log monitoring, and Python-assisted SOC workflows. New work will be documented separately rather than retroactively presented as part of these completed investigations.

## Disclaimer

All testing documented here was conducted in a controlled personal lab for educational and defensive cybersecurity purposes. No unauthorised systems were targeted. Indicators, IP addresses, accounts, and test events are lab artefacts unless a project explicitly states otherwise.

---

**Portfolio owner:** Praharsh Kumar  
**Portfolio focus:** SOC Operations | SIEM | Threat Detection | Incident Response | Windows Security | Active Directory / IAM
