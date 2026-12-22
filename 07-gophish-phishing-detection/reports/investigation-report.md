# Investigation Report 007 — GoPhish Phishing Detection

## Executive summary
A controlled GoPhish campaign was run against a lab-only recipient. GoPhish recorded an email-sent event followed by a tracking-link request, while Wazuh detected GoPhish journal events using two custom rules. A separate manual tracking request was used to validate live log ingestion.

**Disposition:** Campaign and tracking telemetry were detected and investigated. The evidence does not prove mailbox delivery, a human click, credential submission, or account compromise.

## Scope and environment
| Field | Observed value |
|---|---|
| Campaign tool | GoPhish |
| SIEM | Wazuh |
| GoPhish host / agent | Kali Linux — PH03N1X-Kali |
| Manager | Ubuntu 24.04 |
| Test recipient | `soc-analyst@lab.local` |
| Campaign ID | 3 |
| Custom rules | 100201 and 100202 |

No real third-party targets or credentials were used.

## What I did
1. Configured a GoPhish simulation using a lab-only recipient.
2. Created Wazuh Rule 100201 for GoPhish email-sent log events.
3. Created Wazuh Rule 100202 for tracking-link requests containing `rid=`.
4. Validated both rules using `wazuh-logtest`.
5. Ran the campaign and reviewed GoPhish campaign database records.
6. Checked live Wazuh alerts in `alerts.json` and Threat Hunting.
7. Generated a separate manual HTTP request with a test tracking identifier to validate log collection and rule execution.

## Findings and evidence
GoPhish campaign ID 3 (`soc phishing`) recorded:

| UTC timestamp | Recorded event |
|---|---|
| 2026-12-13 23:28:47.737 | Campaign created |
| 2026-12-13 23:28:47.819 | Email-sent event |
| 2026-12-13 23:29:03.113 | Clicked Link event |

The recorded recipient was `soc-analyst@lab.local`, and GoPhish showed the campaign status as `Clicked Link`.

Wazuh generated:
- Rule 100201 — campaign email-send event, Level 5.
- Rule 100202 — tracking-link request, Level 10.

The separate manual request `GET /?rid=PROJECT07-LIVE-CLICK-2` returned HTTP 404 and was recorded in the GoPhish journal. It generated a Level 10 Wazuh alert.

Evidence:
- [Campaign event export](../evidence/campaign-events.csv)
- [Campaign timeline](../docs/evidence/campaign-timeline.txt)
- [Wazuh dashboard](../evidence/dashboard-wazuh.png)

## Issues, mistakes, and investigation caveats
- An email-sent event does not independently prove successful delivery to the recipient's mailbox.
- A tracking request does not independently prove that a human clicked the link; automated email-security scanners may request tracking URLs.
- The manual HTTP 404 test is separate from the campaign's recorded Clicked Link event and must not be presented as the recipient's click.
- The Wazuh alert identified the reporting-agent IP. The client IP embedded in the raw HTTP log had not been extracted into a dedicated Wazuh field.
- No Submitted Data event was established in the campaign records reviewed.

These are evidence and attribution limits, not proof that the simulation failed.

## Result and disposition
**Result:** Both custom rules generated live alerts for the relevant GoPhish log activity.

**Disposition:** Controlled phishing simulation investigated. No credential submission or account compromise established.

## Recommended SOC follow-up
- Correlate tracking requests with email gateway and endpoint telemetry.
- Extract client IP into a dedicated field and validate its provenance.
- Review URL reputation and any submitted-data events separately.
- Consider automated link scanning as an alternative explanation until human interaction is corroborated.

## ATT&CK context
- T1566.002 — Spearphishing Link: context for the controlled email simulation.
- T1204.001 — Malicious Link: contextual only; the request is not independently attributed to a human recipient.

## Limitations
This was a simulation using a lab-only recipient. Evidence does not establish actual mailbox delivery, human interaction, credential theft, or compromise.

---
**Report author:** Praharsh Kumar  
**Project:** [GoPhish Phishing Detection](../README.md)
