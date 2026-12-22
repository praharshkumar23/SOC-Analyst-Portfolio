# Investigation Report 009 — Windows Security Event Log Monitoring

## Executive summary
A Windows 11 endpoint was integrated with Wazuh to monitor local account lifecycle activity. Windows audit policies were enabled, three custom Wazuh rules were created, and existing Wazuh rules provided additional coverage. A temporary lab account was used to validate the alerting workflow.

**Disposition:** True positive detection of authorised lab account administration; no compromise established.

## Scope and environment
| Field | Observed value |
|---|---|
| Endpoint | Windows 11 Home |
| Hostname | Windows-SOC-Endpoint |
| Wazuh agent | 003 |
| Endpoint IP | 192.168.56.102 |
| SIEM manager | Ubuntu 24.04 |
| SIEM | Wazuh 4.14.11 |
| Log source | Windows Security Event Channel |
| Test account | `SOC-P09-Test` |

## What I did
1. Enabled Windows audit subcategories for User Account Management, Security Group Management, Group Membership, and Other Account Management Events for success and failure.
2. Confirmed that the Wazuh agent collected the Windows Security event channel.
3. Created custom rules for account creation (4720), enablement (4722), and password-reset attempts (4724).
4. Used existing Wazuh rules for account modification (4738), disablement (4725), and deletion (4726).
5. Created a temporary local account named `SOC-P09-Test`.
6. Disabled, re-enabled, and removed the test account.
7. Reviewed Wazuh alerts and correlated the initiating account, target account, endpoint, and agent metadata.

## Findings and evidence
| Windows Event ID | Activity | Wazuh rule | Result |
|---|---|---:|---|
| 4720 | Account created | 100401 | Detected |
| 4722 | Account enabled | 100402 | Detected |
| 4724 | Password-reset attempt | 100403 | Detected |
| 4725 | Account disabled | 60111 | Detected |
| 4726 | Account deleted | 60111 | Detected |
| 4738 | Account modified | 60110 | Detected |

The alerts identified:
- Initiating account: `gbenu`.
- Target account: `SOC-P09-Test`.
- Endpoint: `Windows-SOC-Endpoint`.
- Agent ID: `003`.
- Endpoint IP: `192.168.56.102`.

The dashboard query was:

```text
agent.id: "003" AND data.win.eventdata.targetUserName: "SOC-P09-Test"
```

The results contained 10 matching alert records for the controlled test.

Evidence:
- [Wazuh account activity dashboard](../evidence/project-09-wazuh-account-activity-alerts.png)
- [Custom Windows account rules](../rules/project09_windows_account_rules.xml)

## Issues, mistakes, and investigation caveats
No failed collection or detection test is documented. The Wazuh agent was already configured to collect the Windows Security event channel, and the events were observed in the SIEM.

Event ID **4724** represents a password-reset attempt. It should not be reported as proof of a successful password reset unless other evidence confirms the outcome.

Using built-in Wazuh rules for Event IDs 4738, 4725, and 4726 avoided duplicating existing coverage. This was a detection-coverage choice, not a missing implementation.

## Result and disposition
**Result:** All six documented account lifecycle event types were observed and matched by the custom or built-in Wazuh rules.

**Disposition:** True positive detection of authorised lab account administration; no compromise established.

## Recommended SOC follow-up
- Verify the change requester and administrator identity.
- Correlate account events with approved change records.
- Review group membership, logon activity, and subsequent privileged actions.
- Investigate unexpected account enablement, password reset, disablement, or deletion.
- Preserve event details for audit and incident review.

## ATT&CK context
- T1136.001 — Create Account: Local Account.
- T1098 — Account Manipulation.
- T1531 — Account Access Removal.

These mappings describe the types of activity monitored, not malicious intent in the controlled test.

## Limitations
The project covers selected local account lifecycle events on one Windows 11 lab endpoint. It is not a complete enterprise identity-governance or access-certification implementation.

---
**Report author:** Praharsh Kumar  
**Project:** [Windows Security Event Monitoring](../README.md)
