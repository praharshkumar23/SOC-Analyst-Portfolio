# Investigation Report 004 — Network Security Monitoring

## Executive summary
Performed a controlled TCP SYN scan from Kali Linux against an Ubuntu VM on an isolated VirtualBox host-only network. Wireshark captured the packets, Suricata matched a custom SYN-scan signature, and Wazuh ingested the Suricata EVE JSON event and generated a SIEM alert.

**Disposition:** True positive detection of authorised lab scanning; no unauthorised access or compromise was established.

## Scope and environment
| Field | Observed value |
|---|---|
| Traffic source | Kali Linux — 192.168.56.1 |
| Target / sensor | Ubuntu 24.04.5 LTS — 192.168.56.10 |
| Packet capture | Wireshark on `vboxnet0` |
| IDS | Suricata 7.0.3 on `enp0s8` |
| SIEM | Wazuh 4.14.11 |
| Custom Suricata SID | 1000001 |
| Wazuh rule | 86601 |

## What I did
1. Captured baseline traffic between the lab hosts using tcpdump.
2. Reviewed the baseline packet mix in Wireshark.
3. Ran a controlled SYN scan against ports 1–200 on the Ubuntu target.
4. Configured Suricata to monitor Ubuntu's `enp0s8` interface.
5. Added a local rule matching TCP SYN traffic from the Kali lab IP to the Ubuntu lab IP after the configured threshold.
6. Validated the Suricata configuration and confirmed that the local rule loaded.
7. Configured Wazuh Logcollector to monitor `/var/log/suricata/eve.json` as JSON.
8. Verified the alert in Wazuh's alert records and Threat Hunting dashboard.

## Findings and evidence
The baseline capture contained 55 Ethernet frames: 51 IPv4, 31 TCP, 20 ICMP, and 4 ARP frames.

The Nmap scan showed:
- The target host was reachable.
- TCP port 22 (SSH) was open.
- The other 199 scanned TCP ports were closed.
- The scan completed in approximately 1.67 seconds.

Suricata loaded 53,608 rules across two rule files; zero rules failed validation. The custom signature generated SID 1000001 for source `192.168.56.1` and destination `192.168.56.10`.

Wazuh processed the EVE JSON event and generated Rule 86601 at Level 3. The alert was confirmed in `/var/ossec/logs/alerts/alerts.json` and the Wazuh Dashboard.

Evidence:
- [Nmap scan result](../screenshots/nmap-scan-results.png)
- [Suricata alert](../screenshots/suricata-alert.png)
- [Wazuh alert](../screenshots/wazuh-alert.png)
- [Wazuh event details](../screenshots/wazuh-event-details.png)
- [Wireshark SYN scan packets](../screenshots/wireshark-syn-scan.png)

## Issues, mistakes, and investigation caveats
No failed configuration test is documented: Suricata validation reported zero rule failures, and Wazuh ingested the alert.

The investigation identified operational limits:
- The custom signature uses fixed lab source and destination IPs.
- Its packet-count threshold is a heuristic, not proof of malicious scanning.
- Suricata action was `allowed`: traffic was detected but not blocked.
- Repeated alert records represent matching events during the scan, not separate confirmed attacks.
- Suricata severity 2 and Wazuh Level 3 are separate severity scales.

## Result and disposition
**Result:** Detection pipeline validated from packet capture to IDS alert, JSON ingestion, Wazuh alerting, and dashboard visibility.

**Disposition:** True positive detection of authorised test scanning; no confirmed compromise.

## Recommended SOC follow-up
- Validate scan source ownership and the approved test window.
- Review whether exposed services are expected.
- Correlate scan alerts with authentication and endpoint telemetry.
- Tune thresholds against representative traffic before production use.
- Configure prevention separately if blocking is required.

## ATT&CK context
**T1046 — Network Service Discovery** describes the simulated port-scanning behaviour. It does not imply malicious intent.

## Limitations
The sensor only observed traffic visible on its host-only interface. The fixed-IP rule and threshold require adaptation and validation before use outside the lab.

---
**Report author:** Praharsh Kumar  
**Project:** [Network Security Monitoring](../README.md)
