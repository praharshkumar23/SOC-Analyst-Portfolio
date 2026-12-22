# Investigation Report 001 — SSH Brute-Force Detection

## 1. Executive summary

A controlled SSH authentication exercise was performed from Kali Linux against an Ubuntu 24.04.5 LTS host. Wazuh detected repeated failed password-authentication attempts and also recorded an earlier successful SSH authentication event. The investigation correlated SIEM alerts with Linux authentication logs and assessed the event sequence.

**Outcome:** The repeated failed authentications were successfully detected. The activity was an authorised lab simulation; no compromise was established.

## 2. Scope and environment

| Field | Observed value |
|---|---|
| SIEM | Wazuh 4.14.11 |
| Monitored host | Ubuntu 24.04.5 LTS |
| Test host | Kali Linux |
| Log sources | \`/var/log/auth.log\` and journald |
| Source IP | \`192.168.56.1\` |
| Target account | Ubuntu lab user |
| Detection rules | Wazuh 5760 and 5715 |

## 3. What I did

1. Used Kali as the SSH client and Ubuntu as the monitored SSH server.
2. Configured the test to use password authentication so failed attempts would be recorded.
3. Made eight SSH password-authentication attempts with an incorrect password.
4. Reviewed Wazuh Threat Hunting events for failed and successful SSH authentication.
5. Identified the source IP and targeted username.
6. Compared the Wazuh events with Ubuntu authentication logs.
7. Reconstructed the order of the successful and failed events.

## 4. Findings and evidence

| Rule ID | Event | Severity | Finding |
|---|---|---:|---|
| 5760 | SSH authentication failed | 5 | Repeated failed attempts were detected |
| 5715 | SSH authentication succeeded | 3 | A successful login from the same source IP was recorded earlier |

The failed events identified source IP \`192.168.56.1\` and the targeted lab account. The successful event occurred **before** the later simulated failed attempts.

Evidence is available in:
- [Wazuh Rule 5760 — first alert](../screenshots/5760.png)
- [Wazuh Rule 5760 — additional alert](../screenshots/5760_2.png)
- [Wazuh Rule 5715 — successful authentication](../screenshots/5715.png)
- [Ubuntu authentication evidence](../screenshots/5715_2.png)

## 5. Issues, mistakes, and investigation caveats

**Log-source duplication was observed.** Both journald and \`/var/log/auth.log\` were being collected, so the same authentication activity could appear more than once. These duplicate records are a collection-overlap issue, not evidence of additional login attempts.

**Timeline interpretation matters.** The successful login was earlier than the later failed attempts. It must not be described as a successful login caused by, or resulting from, those later attempts.

No other setup failure is documented for this exercise.

## 6. Result and disposition

**Detection result:** Successful.

**Disposition:** True positive detection of simulated SSH password-guessing behaviour; no confirmed compromise.

The alerts proved that the configured monitoring detected repeated failed authentication. They did not establish malicious intent or unauthorised access. The earlier successful login requires separate context and should be investigated independently.

## 7. Recommended SOC follow-up

- Confirm whether the source host and account owner are authorised.
- Review successful logins, session activity, and commands executed.
- Correlate with account changes and other endpoint events.
- Escalate if evidence of unauthorised access or persistence is identified.

## 8. MITRE ATT&CK context

- **T1110.001 — Password Guessing:** repeated attempts using incorrect passwords.
- **T1021.004 — SSH:** remote access using SSH.

These mappings describe the simulated behaviour and do not imply a confirmed attack.

## 9. Limitations

The exercise used a controlled lab source and target. The available events do not establish compromise, successful access resulting from the later failed attempts, or malicious intent.

---

**Report author:** Praharsh Kumar  
**Project:** [SSH Brute-Force Detection](../README.md)  
**Evidence:** [Project screenshots](../screenshots/)
