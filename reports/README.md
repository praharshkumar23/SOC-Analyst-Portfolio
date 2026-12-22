# SOC Investigation Reports

**Author:** Praharsh Kumar  
**Repository:** [SOC Analyst Portfolio](https://github.com/praharshkumar23/SOC-Analyst-Portfolio)

This directory provides a central entry point to the investigation reports for all 12 projects. The project READMEs explain the lab setup and implementation; the reports focus on the analyst's work, evidence, findings, troubleshooting or mistakes, result, disposition, and limitations.

> **Evidence standard:** Reports use only observations documented in the project files and retained evidence. A detection is not automatically proof of compromise. Where no technical mistake or failed test was recorded, the report says so rather than inventing one. Where a test exposed a coverage gap or attribution limitation, it is documented explicitly.

## Report index

| Project | Investigation | Report |
|---|---|---|
| 01 | SSH Brute-Force Detection | [Investigation Report 001](../01-ssh-bruteforce-detection/reports/investigation-report.md) |
| 02 | Privileged Activity and Failed Sudo Authentication | [Investigation Report 002](../02-privilege-escalation/reports/investigation-report.md) |
| 03 | File Integrity Monitoring | [Investigation Report 003](../03-file-integrity-monitoring/reports/investigation-report.md) |
| 04 | Network Security Monitoring | [Investigation Report 004](../04-network-security-monitoring/reports/investigation-report.md) |
| 05 | Suricata HTTP Path Traversal Detection | [Investigation Report 005](../05-suricata-ids/reports/investigation-report.md) |
| 06 | Windows Sysmon Detection with Wazuh | [Investigation Report 006](../06-windows-sysmon-detection/reports/investigation-report.md) |
| 07 | GoPhish Phishing Detection | [Investigation Report 007](../07-gophish-phishing-detection/reports/investigation-report.md) |
| 08 | Threat Intelligence and IOC Hunting | [Investigation Report 008](../08-threat-intelligence-ioc-hunting/reports/investigation-report.md) |
| 09 | Windows Security Event Log Monitoring | [Investigation Report 009](../09-windows-security-event-monitoring/reports/investigation-report.md) |
| 10 | Windows Incident Response and Forensics | [Incident Investigation Report 010](../10-windows-incident-response-forensics/investigation/incident-report.md) |
| 11 | Active Directory Security Monitoring | [Investigation Report 011](../11-active-directory-security-monitoring/investigation-report.md) |
| 12 | CloudLog — Offline Security Log Triage | [Investigation Report 012](../12-cloudlog-offline-log-triage/reports/investigation-report.md) |

## What each report documents

1. **What I did:** the actions and investigation steps actually recorded in the project.
2. **Findings and evidence:** observed events, rule IDs, event IDs, timestamps, relevant fields, screenshots, and supporting files.
3. **Issues, mistakes, and caveats:** configuration or collection gaps, test limitations, attribution problems, false-positive considerations, and interpretation mistakes to avoid.
4. **Result and disposition:** what was detected and what the evidence supports.
5. **Recommended SOC follow-up:** practical analyst actions based on the observed activity.
6. **Limitations:** what the lab evidence does not prove.

Project 12 is a software and detection-engineering investigation rather than a traditional endpoint lab. Its cloud validation uses sample AWS GuardDuty findings; it does not represent a live AWS deployment.

## Important distinctions

- **Detected activity is not automatically malicious activity.** Several projects intentionally generate alerts using controlled test events.
- **A successful detection test is not the same as successful exploitation.** For example, the path-traversal test produced an HTTP 404 response.
- **A replayed event has a different collection context.** Project 06 documents that the archived Windows event was replayed through the Wazuh manager and attributed to manager agent 000.
- **Telemetry collection and alert generation are different outcomes.** Project 10 confirms Event ID 4104 in manager archives, not as a dedicated Wazuh alert.
- **IOC matching does not validate threat reputation.** Project 08 uses controlled test indicators, not confirmed malicious infrastructure.

---

[Back to the portfolio README](../README.md)
