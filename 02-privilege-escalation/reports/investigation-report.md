# Investigation Report 002 — Privileged Activity and Failed Sudo Authentication

## 1. Executive summary

This investigation validated Wazuh monitoring of successful sudo execution and repeated failed sudo authentication on Ubuntu 24.04.5 LTS. The controlled test generated alerts for a successful \`sudo\` operation and three incorrect password attempts.

**Outcome:** Wazuh detected the privileged activity and failed authentication. The exercise was authorised, and the evidence did not establish unauthorised privilege escalation.

## 2. Scope and environment

| Field | Observed value |
|---|---|
| Endpoint | Ubuntu 24.04.5 LTS |
| SIEM | Wazuh 4.14.11 |
| Log sources | \`/var/log/auth.log\` and journald |
| Supporting component | Filebeat 7.10.2 |
| ATT&CK context | T1548.003 — Sudo and Sudo Caching |

## 3. What I did

### Test A — successful sudo execution

I ran:

\`\`\`bash
sudo -k
sudo whoami
\`\`\`

The command returned \`root\`, confirming that the test command ran with elevated privileges.

### Test B — failed sudo authentication

I then ran:

\`\`\`bash
sudo -k
sudo -v
\`\`\`

I entered an incorrect password three times before supplying the correct password. The authentication log recorded the terminal session and sudo validation activity.

## 4. Findings and evidence

| Rule ID | Detection | Severity | Result |
|---|---|---:|---|
| 5402 | Successful sudo to root | 3 | Detected |
| 5503 | PAM user login failed | 5 | Detected |
| 5404 | Three incorrect sudo password attempts | 10 | Detected |

The authentication log contained the following relevant fields:

- Three incorrect password attempts.
- Terminal: \`pts/1\`.
- Target identity: \`root\`.
- Command context: \`validate\`.

Screenshots:
- [Successful sudo — Rule 5402](../screenshots/5402.png)
- [PAM authentication failure — Rule 5503](../screenshots/5503.png)
- [Repeated failed sudo authentication — Rule 5404](../screenshots/rule_5404.png)

## 5. Issues, mistakes, and investigation caveats

The successful \`sudo whoami\` test occurred **before** the later failed-authentication exercise. It should not be presented as the result of those failed attempts.

The three incorrect attempts were followed by the correct password during the authorised lab test. This context supports the controlled-test disposition, but an analyst should not classify similar production activity as benign solely because a later authentication succeeds.

No separate technical setup failure is documented in this project.

## 6. Result and disposition

**Detection result:** All three expected Wazuh detections were observed.

**Disposition:** True positive detection of authorised sudo activity and simulated repeated authentication failures; no confirmed privilege compromise.

The severity of Rule 5404 makes the event worth investigating, but alert severity alone does not establish malicious intent.

## 7. Recommended SOC follow-up

- Verify the account's sudo authorisation.
- Identify the user and terminal session.
- Compare failed and successful authentication timestamps.
- Review commands executed with elevated privileges.
- Check sudoers configuration and privileged group membership for unauthorised changes.
- Correlate with other endpoint activity before escalation.

## 8. ATT&CK context

**T1548.003 — Sudo and Sudo Caching** is relevant to monitoring the use or potential misuse of sudo privileges.

## 9. Limitations

This was an authorised local lab exercise. The observed failed attempts do not demonstrate an attacker, and the successful sudo test does not demonstrate unauthorised privilege escalation.

---

**Report author:** Praharsh Kumar  
**Project:** [Privileged Activity and Failed Sudo Authentication](../README.md)  
**Evidence:** [Project screenshots](../screenshots/)
