# Investigation Report 003 — File Integrity Monitoring

## Executive summary
Configured Wazuh File Integrity Monitoring (FIM) on the Kali Linux lab endpoint and validated detection of file modification, creation, and deletion in `/opt/soc-fim-lab`. All three controlled operations generated the expected Wazuh alerts.

**Disposition:** True positive detection of authorised test activity. No malicious activity or compromise was established.

## Scope and environment
| Field | Observed value |
|---|---|
| SIEM | Wazuh 4.14.11 |
| Endpoint | Kali Linux, PH03N1X-Kali, agent 001 |
| Manager | Ubuntu 24.04.5 LTS |
| Monitored path | `/opt/soc-fim-lab` |
| Mode | Real-time FIM |

## What I did
1. Added the test directory to the agent's `syscheck` configuration with `check_all="yes"` and `realtime="yes"`.
2. Restarted the agent and checked its logs to confirm that the path was registered for real-time monitoring.
3. Created and populated `critical-config.txt` to test modification detection.
4. Created `new-unauthorised-file.txt` to test file creation detection.
5. Deleted the test file to test deletion detection.
6. Reviewed the resulting alerts and the file metadata reported by Wazuh.

## Findings and evidence
| Operation | Wazuh rule | Severity | Observed result |
|---|---:|---:|---|
| File modification | 550 | 7 | Detected |
| File creation | 554 | 5 | Detected |
| File deletion | 553 | 7 | Detected |

For the modification, Wazuh reported changes to size, modification time, and cryptographic hashes. The SHA-256 value changed after the file content was populated. The creation and deletion alerts identified the test file and its metadata; the deletion event retained last-known metadata.

Screenshots:
- [Modification — Rule 550](../screenshots/550.png)
- [Creation — Rule 554](../screenshots/554.png)
- [Deletion — Rule 553](../screenshots/553.png)

## Issues, mistakes, and investigation caveats
No failed configuration or detection test is documented. Agent logs showed that the monitored directory was registered and real-time monitoring started.

The important analyst limitation is that a FIM alert identifies a file change, but does not by itself prove who or what process made the change, whether it was authorised, or why it occurred. Those questions require correlation with authentication, process, and administrative events.

Deleting a disposable test file in this exercise did not demonstrate destructive activity.

## Result and disposition
**Result:** All three controlled file operations were detected.

**Disposition:** True positive detection of intentional lab activity; no compromise established.

## Recommended SOC follow-up
- Prioritise unexpected changes to sensitive configuration and application files.
- Establish approved baselines for critical files.
- Correlate changes with user, process, and authentication activity.
- Validate whether changes align with approved administrative work.
- Review monitoring coverage and exclusions.

## ATT&CK context
The project lists T1565.001 (Stored Data Manipulation) and T1070.004 (File Deletion) as contextual references, not direct mappings of the benign lab operations. T1485 (Data Destruction) is not assigned because deleting a disposable test file did not demonstrate destructive impact.

## Limitations
The test covered one configured directory and three controlled operations. It does not establish coverage across the full endpoint or identify the actor behind a file change.

---
**Report author:** Praharsh Kumar  
**Project:** [File Integrity Monitoring](../README.md)
