# Investigation Report 005 — Suricata HTTP Path Traversal Detection

## Executive summary
A controlled HTTP request containing a directory-traversal pattern was sent to a lab web server. A custom Suricata signature detected the URI, and Wazuh ingested the resulting alert. A benign request was also used as a negative test.

**Disposition:** True positive detection of a controlled traversal-pattern request. The server returned HTTP 404; successful file access, exploitation, or compromise was not demonstrated.

## Scope and environment
| Field | Observed value |
|---|---|
| IDS | Suricata 7.0.3 |
| SIEM | Wazuh 4.14.11 |
| Sensor | Ubuntu 24.04.5 LTS — 192.168.56.10 |
| HTTP test server | Kali Linux — 192.168.56.1:8080 |
| Server | Python `http.server` |
| Monitoring interface | `enp0s8` |
| Suricata SID | 1000002 |
| Wazuh rule | 86601 |

## What I did
1. Created a temporary HTTP test directory and served it from Kali on port 8080.
2. Sent a normal HTTP GET request to establish benign behaviour.
3. Sent a traversal-pattern request while preserving the URI using curl's `--path-as-is` option.
4. Created a custom Suricata signature to inspect the raw HTTP URI for the literal `../` sequence.
5. Validated the Suricata configuration and restarted the service to load the signature.
6. Reviewed the EVE JSON event and confirmed Wazuh ingestion and indexing.

## Findings and evidence
| Test | HTTP result | Custom SID 1000002 |
|---|---|---|
| Benign request to `/` | 200 OK | No alert |
| Request to `/../../etc/passwd` | 404 File not found | Alert generated |

Suricata reported SID 1000002, signature `LOCAL HTTP Path Traversal Attempt`, source 192.168.56.10, destination 192.168.56.1:8080, severity 1, and action `allowed`.

Wazuh generated Rule 86601 at Level 3. The indexed event included the HTTP method, status, requested URI, source/destination addresses, and Suricata signature ID.

Evidence:
- [Suricata alert](../screenshots/path-traversal-suricata-alert.png)
- [Wazuh alert](../screenshots/path-traversal-wazuh-alert.png)
- [Wazuh event details](../screenshots/path-traversal-wazuh-alert-2.png)

## Issues, mistakes, and investigation caveats
The traversal-pattern request returned **404 File not found**. This is a successful detection test, not a successful exploitation test. The evidence does not show that `/etc/passwd` was disclosed.

Suricata action was `allowed`, so the traffic was detected but not blocked. Suricata severity 1 and Wazuh Level 3 are separate scales. Wazuh's `firedtimes` is a rule counter, not a count of unique attacks.

The custom signature searches for the literal `../` sequence. It may miss encoded or alternative traversal forms, and legitimate application requests could potentially match. Further testing is needed before production use.

No failed configuration test is recorded; Suricata validation completed successfully.

## Result and disposition
**Result:** The positive traversal-pattern test was detected; the benign negative test did not trigger the custom signature.

**Disposition:** Controlled suspicious-request detection; no successful exploitation, file disclosure, or compromise established.

## Recommended SOC follow-up
- Review the full request and response with web-server logs.
- Check whether the application normalises and restricts file paths.
- Test encoded traversal patterns and representative legitimate traffic.
- Use application-layer prevention controls where required.

## Security reference
- **CWE-22 — Improper Limitation of a Pathname to a Restricted Directory (Path Traversal).**
- OWASP path-traversal and access-control guidance provides defensive context.

T1190 is not assigned as a direct ATT&CK mapping: the service was private to the lab and successful exploitation was not demonstrated.

## Limitations
The rule is restricted to lab addresses and port 8080, matches a literal URI pattern, and detects but does not block requests or determine exploit success.

---
**Report author:** Praharsh Kumar  
**Project:** [Suricata HTTP Path Traversal Detection](../README.md)
