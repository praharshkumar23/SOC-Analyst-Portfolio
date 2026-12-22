# Investigation Report 012 — CloudLog Offline Security Log Triage and GuardDuty Cross-Validation

## 1. Executive summary

This report documents the development and validation work recorded for CloudLog, a local-first log triage and investigation tool. The tool parses multiple log formats, normalizes events, applies deterministic and explainable detection rules, correlates related events into incidents, and presents investigation evidence and recommended next steps.

The project was also cross-validated against a separate set of 2,000 sample AWS GuardDuty findings previously analyzed in a Splunk project. The project record reports exact source-IP extraction for all 2,000 findings and consistent source-severity classification. It also documents multiple defects found during testing of public logs and adversarial inputs, followed by fixes and regression tests.

**Overall outcome:** The project demonstrates software-assisted SOC triage, log normalization, detection engineering, event correlation, cloud-finding parsing, and iterative defect investigation. It does not establish production detection accuracy or live cloud monitoring.

## 2. Scope and project references

| Field | Details |
|---|---|
| Project | CloudLog |
| Owner | Praharsh Kumar |
| Source repository | [praharshkumar23/CloudLog](https://github.com/praharshkumar23/CloudLog) |
| Main application | Single-file browser application, `index.html` |
| Source code | Modular JavaScript under `src/` |
| Test framework | Node-based test scripts and regression harnesses |
| Primary references | [Complete project record](https://github.com/praharshkumar23/CloudLog/blob/main/docs/PROJECT-RECORD.md), [Detection guide](https://github.com/praharshkumar23/CloudLog/blob/main/docs/DETECTION.md) |
| Cloud validation | 2,000 sample AWS GuardDuty findings cross-checked against the related Splunk project |

CloudLog is an offline-first investigation assistant, not a SIEM or EDR replacement. Its primary detection engine is deterministic and heuristic. Optional AI explanations and threat-intelligence enrichment are separate opt-in features.

## 3. What I built

The tool was designed to accept security data from several formats and sources, normalize fields into a common event model, then perform initial triage and correlation.

### Parsing and normalization

The project documentation describes parsers and normalizers for JSON, NDJSON, CSV/TSV, syslog, CEF, Apache/CLF, logfmt, classic PCAP, and source-specific handling for Windows/Sysmon, Zeek, AWS GuardDuty, and SIEM exports such as Splunk, Wazuh, and Sentinel.

The normalized event model enables common fields—such as timestamp, actor, action, IP address, process/command context, domains, URLs, and hashes—to be used across different vendor formats.

### Detection and incident investigation

The project records:
- Deterministic MITRE ATT&CK-mapped signatures.
- Raw web-payload inspection and normalization for common encoding variants.
- Aggregate detections for multi-event patterns such as repeated failed logins.
- Correlation using shared entities and, where present, process GUIDs, logon IDs, and session IDs.
- Incident prioritisation with confidence, risk, counter-evidence, and analyst next steps.
- Timeline, attack-chain, evidence-graph, incident-detail, and report-export features.
- User-managed allow/block lists and custom rules.

### Analyst-configurable detection options

The application includes a **My rules & IOCs** area so a user can tune the detections to their own environment rather than relying only on the built-in rule set.

| Option | Implemented behaviour |
|---|---|
| Custom rules | Add a named keyword or JavaScript-compatible regular-expression pattern, set high / medium / low severity, test it against the current filtered or loaded events, and apply it. The rule examines the event action and raw event text. |
| IOC blocklist | Import IPs, domains, URLs, or hashes. Events matching imported indicators receive a known-bad IOC finding. |
| Allowlist | Add known-good IPs, actors/users, and extracted indicators to reduce noise from trusted activity. Allowlist evaluation precedes blocklist evaluation, so overlapping entries should be reviewed carefully. |
| YARA-subset rules | Parse supported string and regex declarations with simple any/all/N-of conditions. This is not a full YARA engine; hex strings and PE modules are unsupported. |
| Asset criticality | Assign a 1–10 criticality value to a hostname or IP for investigation prioritisation context. |

The user can test a proposed custom rule before adding it. Custom rules, IOC blocklist entries, allowlist entries, analyst memory, and asset criticality are saved in browser local storage. The JSON **Export rules & IOCs** file contains custom rules, blocklist, allowlist, and asset criticality. Imported preferences are merged with the existing saved configuration. YARA-subset text is preserved as part of saved case data rather than the quick preferences export.

These controls are user-managed configuration, not automatic learning. An analyst must validate the rule logic, indicator source, and false-positive impact. A blocklist match indicates a match to an imported indicator; it does not independently prove malicious intent or compromise.

## 4. What I did during validation

1. Built and refined parsers for multiple event formats and vendor-specific field layouts.
2. Tested source normalization against labelled lab SIEM data and log formats from Wazuh and Sentinel.
3. Built and tested deterministic detection rules for authentication, endpoint, web, cloud, and other security events.
4. Added raw-payload detection and canonicalization after the initial tests showed that label-based detection did not identify enough unlabelled payload samples.
5. Tested evasion patterns such as URL encoding, double/triple encoding, comment insertion, mixed case, HTML entities, null bytes, and Log4Shell-style obfuscation.
6. Tested correlation logic and incident output against public web, SSH, and operational log samples.
7. Reviewed parser, classification, correlation, performance, and reporting defects; verified each accepted fix with tests.
8. Cross-validated GuardDuty parsing and category mapping using 2,000 sample findings referenced in the separate AWS GuardDuty/Splunk project.
9. Added regression, fuzz, worker-parity, and smoke tests to reduce the risk of reintroducing known defects.

## 5. Cloud-log validation — AWS GuardDuty

The project record describes a comparison against 2,000 sample AWS GuardDuty findings from the separate [AWS GuardDuty Log Analysis using Splunk repository](https://github.com/praharshkumar23/AWS-GuardDuty-Log-Analysis-using-Splunk).

### Findings

| Check | Observed result |
|---|---|
| Source IP | CloudLog matched the source IP extracted by the Splunk field `service.action.remoteIpDetails.ipAddressV4` for 2,000/2,000 findings |
| High severity | 596 GuardDuty High findings were classified as Malicious |
| Medium / Low severity | Classified as Suspicious |
| Finding coverage | Brute Force, Recon, IAM abuse, Crypto/Malware/C2, and S3 categories were all detected in the documented comparison |
| ATT&CK mapping improvement | Added GuardDuty-type-specific mappings and six regression tests |

The project record says the first pass detected all five categories but did not map every category to a specific ATT&CK technique. Recon, Crypto, Backdoor/C2, S3, and IAM-abuse mappings were then added based on the GuardDuty taxonomy and guarded by the GuardDuty `type` field.

### Interpretation

This validates parsing consistency and mapping agreement against the sample finding labels used in the comparison. Because GuardDuty's own severity and type fields are reference values—and the tool can use those fields—the result is not an independent test of whether CloudLog discovers previously unknown malicious activity.

This was not a live AWS account deployment, continuous CloudTrail collection, or production cloud incident response.

## 6. Findings, bugs, and fixes

The project record documents a substantial validation and debugging cycle. The following examples illustrate the most important issues and the corresponding changes.

| Issue found | Evidence / impact recorded | Fix recorded |
|---|---|---|
| CSV/formula-injection false positive | A bare arithmetic regex matched dates such as `2025-04-25` and flagged 2,861 benign `GET /index.html` events | Required a spreadsheet function or command rather than arithmetic alone |
| SSH brute-force under-correlation | A real SSH log had 1,257 attempts but only 17 were initially correlated; grouping by username fragmented password spraying, and raw syslog source IP extraction was weak | Improved source-IP extraction and grouped attempts by source; the project record reports 1,190 attempts correlated across 32 IPs after the fix |
| Timestamp gaps | Apache error-log ctime and HealthApp compact timestamps were left empty, breaking portions of timelines and time-window correlation | Added ctime and compact timestamp parsing with regression tests |
| Over-correlation | One incident grouped 615 events across 180 distinct IPs | Added a distinct-source hub guard to reduce unrelated-source merging |
| Wrong MITRE technique mapping | 206 web referrers were incorrectly labelled as phishing email activity | Restricted phishing mapping to email context and added a separate web-referrer classification |
| Detection signature gaps | OWASP payloads, encoding evasion, CSV injection, XPath, C2, and exfiltration patterns were initially missed or incompletely detected | Added payload signatures, normalization, and additional detection families |
| Epoch / IPv6 / null-byte parsing gaps | External review and code testing identified numeric epoch, IPv6 extraction, and null-byte normalization gaps | Corrected the relevant parsing paths and added regression coverage |
| Performance bottleneck | 50k-event processing took about 24.5 seconds in the documented benchmark | Cached expensive per-event normalization and serialization; total processing reduced to about 13 seconds |
| Stale detection cache | On large files, changes to custom rules or IOC lists could leave old cached detections visible | Added cache invalidation on preference changes and case load |
| Untrusted log content | Attacker-controlled input rendered into HTML could create stored/DOM XSS risk | Hardened output escaping for text and HTML-attribute contexts |

The full project record includes further issue-by-issue analysis and distinguishes confirmed bugs from review suggestions that were intentionally not changed.

## 7. Test results recorded

| Test layer | Result documented |
|---|---|
| General test batteries | Approximately 383 assertions recorded in the project/CV write-up |
| 960-case attack/evasion corpus | 960/960 in the final documented iteration |
| Per-rule regression | 31/31 checks across 14 rule families |
| Parser fuzzing | 653 adversarial inputs plus 16 detection-path ReDoS cases; 0 crashes, 0 hangs, 0 ReDoS observed |
| Web Worker parity | 7 checks; worker output matched the synchronous path in the Node harness |
| Full-model log sweep | 13 logs processed with 0 crashes or thrown exceptions in the documented sweep |
| Performance | 50k events: total processing improved from about 24.5s to about 13s in the recorded benchmark |

### How to interpret these numbers

The 960-case corpus and most positive/negative tests were authored as part of the project. They demonstrate regression coverage and consistent behaviour on those test cases—not certified real-world accuracy. The public real-log samples were useful for discovering bugs, but they do not represent a production-scale labelled benchmark.

The project record says the logic was verified in Node. It explicitly notes that full real-browser verification of the UI/Worker plumbing was not completed during that validation cycle.

## 8. Result and assessment

**Result:** CloudLog's documented parser, detection, correlation, GuardDuty mapping, and regression-test improvements were implemented and validated against the recorded test sets.

**What the work demonstrates:**
- Parsing and normalization across security log formats.
- Detection rule design and MITRE ATT&CK mapping.
- Correlation of events into investigations.
- GuardDuty finding-field extraction and category mapping.
- Root-cause analysis of false positives, missed detections, time parsing, attribution, and performance.
- Regression testing and security-conscious handling of untrusted log input.

**What it does not prove:**
- Production accuracy or guaranteed attack detection.
- Live AWS deployment, live cloud audit monitoring, or response to a real cloud incident.
- Replacement of a SIEM, EDR, or qualified incident responder.
- Full real-browser verification from the Node test results.

## 9. Analyst and engineering recommendations

- Validate all findings in the original log source before closing or escalating an incident.
- Keep source severity and tool-generated heuristic severity distinguishable.
- Maintain separate positive and negative regression samples for every detection family.
- Test new parsers on independent, messy real-world logs before claiming production readiness.
- Record missing fields and data-completeness limits so analysts do not mistake lack of telemetry for lack of activity.
- Continue browser-based verification and performance testing with large representative datasets.
- Keep any optional external enrichment or AI use explicit so analysts understand when data leaves the local environment.

## 10. Source documentation and evidence

- [CloudLog source repository](https://github.com/praharshkumar23/CloudLog)
- [Complete Project Record — implementation, tests, bugs, and fixes](https://github.com/praharshkumar23/CloudLog/blob/main/docs/PROJECT-RECORD.md)
- [Detection architecture and evaluation](https://github.com/praharshkumar23/CloudLog/blob/main/docs/DETECTION.md)
- [Security model](https://github.com/praharshkumar23/CloudLog/blob/main/SECURITY.md)
- [Changelog](https://github.com/praharshkumar23/CloudLog/blob/main/CHANGELOG.md)
- [Test suite directory](https://github.com/praharshkumar23/CloudLog/tree/main/tests)
- [Related AWS GuardDuty / Splunk project](https://github.com/praharshkumar23/AWS-GuardDuty-Log-Analysis-using-Splunk)

---

**Report author:** Praharsh Kumar  
**Project:** [CloudLog — Offline Security Log Triage](../README.md)
