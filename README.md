<div align="center">

# SOC Analyst Portfolio

### Praharsh Kumar

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&color=38BDF8&center=true&vCenter=true&width=850&lines=SOC+Operations+%7C+SIEM+Monitoring;Threat+Detection+%7C+Incident+Response;Windows+Security+%7C+Active+Directory)](https://github.com/DenverCoder1/readme-typing-svg)

[![Portfolio Projects](https://img.shields.io/badge/Portfolio-12_Projects-0A66C2?style=for-the-badge&logo=github)](https://github.com/praharshkumar23/SOC-Analyst-Portfolio)
![Wazuh](https://img.shields.io/badge/Wazuh-4.14.11-3B82F6?style=for-the-badge)
![Suricata](https://img.shields.io/badge/Suricata-7.0.3-EF4444?style=for-the-badge)
![Lab](https://img.shields.io/badge/Environment-Personal_Home_Lab-16A34A?style=for-the-badge)

[GitHub Profile](https://github.com/praharshkumar23) · [Explore the 12 Projects](#project-directory)

</div>

---

## 👋 About this portfolio

This repository documents my hands-on SOC investigations and security tooling work: 11 controlled home-lab investigations and CloudLog, a separate offline log triage application.

For the lab projects, I generate controlled security events, validate telemetry, review alerts, correlate evidence, and document investigation findings. For CloudLog, I built and tested a multi-format triage tool with explainable detections, event correlation, and optional analyst-configurable rules and IOC lists.

> [!IMPORTANT]
> **Portfolio scope:** Projects 01–11 document controlled lab investigations and detection exercises; Project 12 documents CloudLog, a local-first security log triage tool. These are personal lab and software projects, not claims of production incident-response experience. CloudLog's GuardDuty validation used sample findings, not a live AWS deployment. Each lab project documents its own environment and evidence; IP addresses and network interfaces may differ between investigations as the virtual network configuration changed.

## 📌 Portfolio at a glance

| Area | Details |
|---|---|
| **Documented projects** | 12 projects: 11 SOC lab investigations and one offline log-triage tool |
| **Primary SIEM** | Wazuh 4.14.11 |
| **Network monitoring** | Suricata 7.0.3 and Wireshark |
| **Endpoint telemetry** | Sysmon, Windows Security logs, PowerShell Script Block Logging, Linux authentication logs |
| **Identity monitoring** | Windows Server 2025 Active Directory |
| **Lab platform** | Oracle VirtualBox |
| **Operating systems** | Ubuntu 24.04.5 LTS, Kali Linux, Windows 11, Windows Server 2025 |
| **Cloud-log tooling** | CloudLog — local-first multi-format log parsing, triage, correlation, custom rules, and IOC management |

<a id="project-directory"></a>

## 🧭 Project directory

Each project links to its own documentation, including the lab setup, test procedure, detection logic, investigation notes, and available evidence.

| # | Project | What it demonstrates | Main detection / evidence |
|:--:|---|---|---|
| **01** | [SSH Brute-Force Detection](01-ssh-bruteforce-detection/README.md) | Linux authentication monitoring, event correlation, and timeline reconstruction | Wazuh Rules **5760** and **5715**; /var/log/auth.log |
| **02** | [Privileged Activity and Failed Sudo Authentication](02-privilege-escalation/README.md) | Sudo monitoring and failed privileged-authentication analysis | Wazuh Rules **5402**, **5503**, and **5404** |
| **03** | [File Integrity Monitoring](03-file-integrity-monitoring/README.md) | Detection of file creation, modification, and deletion | Wazuh FIM; Rules **550**, **554**, and **553** |
| **04** | [Network Security Monitoring](04-network-security-monitoring/README.md) | Packet analysis, TCP SYN scan detection, and SIEM integration | Wireshark, Suricata SID **1000001**, Wazuh Rule **86601** |
| **05** | [Suricata HTTP Path Traversal Detection](05-suricata-ids/README.md) | Custom HTTP inspection rule with positive and negative testing | Suricata SID **1000002**; Wazuh Rule **86601** |
| **06** | [Windows Sysmon Detection Engineering](06-windows-sysmon-detection/README.md) | Process-creation telemetry and custom Wazuh rule validation | Sysmon Event ID **1**; Wazuh Rule **100100** |
| **07** | [GoPhish Phishing Detection](07-gophish-phishing-detection/README.md) | Controlled phishing simulation monitoring and email-event analysis | GoPhish, Mailpit, Wazuh Rules **100201** and **100202** |
| **08** | [Threat Intelligence and IOC Hunting](08-threat-intelligence-ioc-hunting/README.md) | IOC list creation, matching, and alert investigation | Controlled test IOC; Wazuh Rule **100301** |
| **09** | [Windows Security Event Monitoring](09-windows-security-event-monitoring/README.md) | Account lifecycle monitoring and Windows event analysis | Event IDs **4720**, **4725**, and **4726** |
| **10** | [Windows Incident Response and Forensics](10-windows-incident-response-forensics/README.md) | PowerShell logging, endpoint telemetry validation, and timeline analysis | Sysmon Event ID **1**; PowerShell Event ID **4104**; Wazuh Rule **92027** |
| **11** | [Active Directory Security Monitoring](11-active-directory-security-monitoring/README.md) | Identity lifecycle, group-membership auditing, and privileged-group monitoring | Event IDs **4720**, **4722**, **4738**, **4726**, **4728**, and **4729**; Rule **100501** |
| **12** | [CloudLog — Offline Security Log Triage](12-cloudlog-offline-log-triage/README.md) | Multi-format log parsing, MITRE ATT&CK mapping, incident correlation, and analyst-specific custom rules / IOC blocklists / allowlists | Windows/Sysmon, Zeek, GuardDuty sample findings, syslog; 2,000-finding GuardDuty cross-validation |


## 📑 Investigation reports

The project guides describe the lab setup, detection logic, and technical implementation. The separate investigation reports focus on the analyst's work: **what I did, what the evidence showed, issues or mistakes identified, the result and disposition, and the limits of the investigation**.

[Browse all 12 investigation reports](reports/README.md)


## 🏗️ Home lab architecture — Projects 01–11

The following diagram shows the high-level telemetry flow for the 11 endpoint, network, and identity lab investigations. Project 12, CloudLog, is a separate browser-based log triage application; its processing workflow and screenshots are documented in the [Project 12 guide](12-cloudlog-offline-log-triage/README.md). Individual lab project documentation contains the exact topology, monitored interfaces, host addresses, and log sources used for that investigation.

~~~mermaid
flowchart LR
    subgraph LAB["Personal home lab"]
        L["Linux endpoints<br/>Authentication and sudo logs"]
        W["Windows endpoints<br/>Security, Sysmon and PowerShell logs"]
        K["Kali Linux<br/>Controlled network activity"]
    end

    S["Suricata sensor<br/>Network events / EVE JSON"]
    M["Wazuh Manager<br/>Agent events and Suricata alerts"]
    I["Wazuh Indexer<br/>Search and storage"]
    D["Wazuh Dashboard<br/>Alert review and investigation"]

    L --> M
    W --> M
    K -->|Test traffic| S
    S -->|EVE JSON| M
    M --> I
    I --> D
~~~

### Core lab components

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

## 🔎 Investigation methodology

I use a repeatable workflow to investigate activity and avoid treating every alert as a confirmed incident.

1. **Generate or observe** a controlled security event.
2. **Validate telemetry** and confirm that the expected event was collected.
3. **Review the alert** alongside the underlying log, event, or packet evidence.
4. **Identify context** such as affected systems, accounts, processes, network indicators, and timestamps.
5. **Correlate events** and reconstruct the available timeline.
6. **Map behaviour** to MITRE ATT&CK where the evidence supports the mapping.
7. **Document the outcome** with an evidence-based assessment, limitations, and recommended next steps.

> **Analyst principle:** A detection is not automatically proof of compromise. A failed login, suspicious HTTP request, or privileged-group alert may be worth investigating without proving that an account or system was compromised.

## 🧰 Skills demonstrated

<details>
<summary><strong>🛡️ SOC operations and investigation</strong></summary>

- Alert triage, event validation, evidence review, and incident disposition.
- Log analysis, event correlation, and timeline reconstruction.
- MITRE ATT&CK mapping and analyst response recommendations.

</details>

<details>
<summary><strong>📊 SIEM and detection engineering</strong></summary>

- Wazuh monitoring, agent telemetry, alert investigation, and dashboard searches.
- Custom Wazuh rules and JSON event ingestion.
- Analyst-defined keyword / regex detection rules, IOC blocklists, allowlists, and YARA-subset rules in CloudLog.
- Suricata signatures, EVE JSON analysis, and network-alert validation.

</details>

<details>
<summary><strong>💻 Endpoint and identity security</strong></summary>

- Linux authentication and sudo activity analysis.
- Windows Security logs, Sysmon process creation, and PowerShell Script Block Logging.
- Active Directory users, OUs, security groups, account auditing, and privileged-group monitoring.
- File Integrity Monitoring and IOC matching.

</details>

<details>
<summary><strong>🌐 Network and email security</strong></summary>

- Wireshark packet analysis and TCP scan interpretation.
- HTTP request inspection and path-traversal pattern detection.
- Controlled phishing simulation monitoring with GoPhish and Mailpit.

</details>

## 🗂️ How to review a project

For each investigation, start with its project README. It explains the relevant lab setup, test method, detection logic, observed results, analyst assessment, limitations, and screenshot evidence where available.

For a representative walkthrough, start here:

- [Project 01 — SSH Brute-Force Detection](01-ssh-bruteforce-detection/README.md): authentication triage.
- [Project 04 — Network Security Monitoring](04-network-security-monitoring/README.md): packet analysis and network alerts.
- [Project 05 — Suricata HTTP Path Traversal Detection](05-suricata-ids/README.md): custom network detection.
- [Project 10 — Windows Incident Response and Forensics](10-windows-incident-response-forensics/README.md): Windows telemetry and timeline analysis.
- [Project 11 — Active Directory Security Monitoring](11-active-directory-security-monitoring/README.md): identity and privileged-group monitoring.
- [Project 12 — CloudLog](12-cloudlog-offline-log-triage/README.md): multi-source log triage, GuardDuty sample-data validation, and analyst-configurable rules and IOCs.

## 🚀 What's next

This is an evolving learning portfolio. A next step for the cloud-log work is to validate additional cloud audit sources, such as CloudTrail, using clearly documented datasets. The current GuardDuty validation in Project 12 uses sample findings; it is not a live AWS deployment. New work will be documented separately rather than presented as completed.

## ⚠️ Disclaimer

Projects 01–11 were tested in controlled personal lab environments for educational and defensive cybersecurity purposes. Project 12 was validated with local test datasets and documented sample security logs, including sample AWS GuardDuty findings. No unauthorised systems were targeted. Indicators, IP addresses, accounts, and test events are lab artefacts unless a project explicitly states otherwise.

---

<div align="center">

**Praharsh Kumar**  
[GitHub Profile](https://github.com/praharshkumar23) · [SOC Analyst Portfolio](https://github.com/praharshkumar23/SOC-Analyst-Portfolio)

*SOC Operations · SIEM · Threat Detection · Incident Response · Windows Security · Active Directory / IAM*

</div>
