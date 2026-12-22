# Project 12 — CloudLog: Offline Security Log Triage and Investigation Tool

<div align="center">

[![Source Repository](https://img.shields.io/badge/Source-CloudLog-2563EB?style=for-the-badge&logo=github)](https://github.com/praharshkumar23/CloudLog)
[![Mode](https://img.shields.io/badge/Mode-Offline--first-16A34A?style=for-the-badge)](https://github.com/praharshkumar23/CloudLog)
[![Testing](https://img.shields.io/badge/Tests-Node_CI-7C3AED?style=for-the-badge)](https://github.com/praharshkumar23/CloudLog/actions/workflows/ci.yml)

**A local-first tool for parsing, triaging, correlating, and investigating security logs.**

</div>

## 1. Project overview

CloudLog is a single-file, offline-first security log triage and investigation tool. It runs in a browser and helps an analyst perform an initial review of logs from different products without first sending those logs to a server.

The tool detects the input format, normalizes fields into a common event model, applies deterministic and explainable detection rules, correlates related events into incidents, assigns investigation priority, and presents evidence and recommended next steps.

**My objective:** make an initial multi-source log review easier while keeping the analyst in control of the final decision.

> **Important scope:** CloudLog is a triage assistant, not a SIEM, EDR, or replacement for analyst judgement. Its detections are heuristic and must be validated against the original event and source system.

**Source repository:** [github.com/praharshkumar23/CloudLog](https://github.com/praharshkumar23/CloudLog)

## 2. Application preview

The source CloudLog repository contains these application views:

| Summary and verdict | Incident investigation |
|---|---|
| ![CloudLog summary](https://github.com/user-attachments/assets/f528ea93-9ce4-4366-8dbf-4d957db343bf) | ![CloudLog investigate view](https://github.com/user-attachments/assets/c37d43bd-acaf-4461-9cbe-89468463d293) |

| Hunt workbench | Evidence graph |
|---|---|
| ![CloudLog hunt workbench](https://github.com/user-attachments/assets/e8ad26be-d48f-4545-a521-d36c3decfc68) | ![CloudLog evidence graph](https://github.com/user-attachments/assets/94a38f3d-781f-4799-ab37-c5fda6eb916d) |

## 3. What I built

### 3.1 Input parsing and normalization

The project documentation records support for:

- JSON and NDJSON.
- CSV and TSV.
- Syslog (BSD and RFC5424), CEF, Apache/CLF, and logfmt/key-value.
- Source-specific handling for AWS GuardDuty, Zeek, Windows/Sysmon, and Splunk, Wazuh, and Sentinel exports.
- Classic libpcap \`.pcap\` / \`.cap\` parsing.

Source-specific fields are mapped to a common event structure so events can be searched and correlated across formats.

### 3.2 Detection and investigation

The application includes:

- Deterministic, explainable detection rules mapped to MITRE ATT&CK.
- Raw web-payload signatures and normalization for common encoding/evasion patterns.
- Aggregate detections for multi-event patterns such as repeated failed logins.
- Correlation using IPs, accounts, hashes, domains, process GUIDs, logon IDs, and session IDs when those fields are present.
- Incident priority, confidence, risk, counter-evidence, and recommended next steps.
- Timeline, attack-chain, evidence-graph, and event/incident investigation views.
- Hunt filters and CSV/JSON export.
- Case management and AES-256-GCM encrypted case export.
- Optional AI explanations and optional threat-intelligence enrichment. These are opt-in capabilities, not required for local parsing and detection.

### 3.3 Analyst-specific customization — optional user controls

A user does not have to rely only on the built-in rules. CloudLog provides a **My rules & IOCs** area so each analyst can tune triage for their own environment and log sources.

| User option | What it does |
|---|---|
| **Custom detection rule** | Add a named keyword or JavaScript-compatible regular-expression rule, choose high / medium / low severity, test it against the current data, and apply it. |
| **IOC blocklist** | Import known-bad IP addresses, domains, URLs, or file hashes. Matching events are surfaced as known-bad IOC matches. |
| **Allowlist** | Add known-good IPs, users/actors, and extracted indicators to reduce noise from trusted activity. |
| **YARA-subset rules** | Add supported string and regular-expression rules with simple conditions. This is a limited YARA-style subset, not the complete YARA engine. |
| **Asset criticality** | Set a value from 1–10 for a hostname or IP so the analyst can give important assets more context during prioritisation. |

These options are **user-controlled**. They do not mean CloudLog automatically learns a user's environment or that an imported indicator is guaranteed to be malicious.

#### How a user can add a custom detection rule

1. Open **＋ Rule** or **Detection rule** in the sidebar.
2. Enter a rule name and the keyword or pattern to match.
3. Select severity: **high**, **medium**, or **low**.
4. Enable **regex** when the pattern is a regular expression. Otherwise, CloudLog performs a case-insensitive text match.
5. Click **Test** to see how many events in the current filtered dataset (or loaded dataset when no filter is active) match the pattern.
6. Click **Add rule** to save and apply it to the current data.

The custom rule checks the event's action and raw event text. It is not a full field-based rule builder. Custom regexes are not protected by a reliable execution timeout or complexity bound, so use simple trusted patterns and do not import regex rules from untrusted sources without review. Test the rule against both expected matches and benign events before relying on it.

#### How a user can import their own intelligence

1. Open **Import intel** in the sidebar.
2. Paste known-bad indicators into the **Known-bad IOCs** box, one per line, or import a text file. Click **Apply blocklist**.
3. Add trusted IPs, users, or domains to the **Allow-list** and click **Apply allow-list**.
4. Add hostname/IP and criticality values (1–10) in the **Asset criticality** section if needed.
5. Paste supported YARA-subset rules or import a \`.yar\` file, then click **Apply YARA**.

**Important:** an IOC match is only as trustworthy as its source and freshness. Review indicator provenance and the event context before escalating or blocking anything. Allow-listed values are checked before the blocklist in CloudLog's severity evaluation, so do not put the same value in both lists unless that precedence is intentional.

#### Saving, importing, and reusing settings

- Custom rules, IOC blocklist entries, allowlist entries, and asset-criticality settings are saved in the browser's local storage.
- The **Export rules & IOCs** option downloads a JSON preferences file containing custom rules, blocklist entries, allowlist entries, and asset criticality.
- **Import** merges the imported custom rules and lists with existing saved preferences; it does not simply replace the current configuration.
- YARA-subset text is included in a saved case file. It is separate from the quick **Export rules & IOCs** preferences file.
- Changing rules or IOC lists invalidates the detection cache so the loaded data is reevaluated.

The local storage is browser-specific. Export the JSON configuration if you need to reuse the same rules and lists in another browser profile or environment.

## 4. Cloud-log validation — AWS GuardDuty sample findings

The CloudLog project record documents cross-validation against **2,000 sample AWS GuardDuty findings** associated with the separate [AWS GuardDuty Log Analysis using Splunk project](https://github.com/praharshkumar23/AWS-GuardDuty-Log-Analysis-using-Splunk).

This was a sample-data validation of CloudLog's GuardDuty parser and mapping logic. It was **not** a live AWS account deployment, continuous CloudTrail collection, or a production cloud incident.

| Validation area | Recorded result |
|---|---|
| Source-IP extraction | Exact match with the Splunk field \`service.action.remoteIpDetails.ipAddressV4\` for 2,000/2,000 findings |
| GuardDuty High severity | 596 findings classified as Malicious, matching the source severity category |
| Medium / Low severity | Classified as Suspicious |
| Finding categories reviewed | Brute Force, Recon, IAM abuse, Crypto/Malware/C2, and S3 |
| Category-to-ATT&CK mapping | Added specific mappings for the five categories and six regression tests |

The project record documents these category mappings:

| GuardDuty category | ATT&CK mapping recorded in the project |
|---|---|
| Recon | T1595 |
| Crypto / resource hijacking | T1496 |
| Backdoor / C2 | T1071 |
| S3 data access | T1530 |
| IAM abuse / valid-account context | T1078 |

The initial cross-check showed that some categories were detected by source severity but did not yet map to a specific ATT&CK technique. GuardDuty taxonomy mappings were then added and gated on the GuardDuty \`type\` field.

> **Interpretation:** GuardDuty's own \`type\` and \`severity\` fields were used as validation references, and CloudLog's rules partly consume those fields. The 2,000/2,000 source-IP match demonstrates parsing consistency; it is not an independent measure of real-world detection accuracy or proof of new threat discovery.

## 5. Testing and validation results

The original project record documents these test layers:

| Test area | Result recorded | What it demonstrates |
|---|---:|---|
| Unit / format / coverage / OWASP checks | Approximately 383 assertions | Regression and functional coverage |
| Attack and evasion corpus | 960/960 in the final documented iteration | Consistency on the authored test corpus |
| Per-rule regression | 31/31 checks | Positive and negative samples across 14 rule families |
| Parser fuzzing | 653 adversarial inputs and 16 detection-path ReDoS cases; 0 crashes, hangs, or ReDoS observed | Robustness against the tested malformed inputs |
| Web Worker parity | 7 checks | Worker output matched the synchronous engine in the Node test harness |
| Multi-log regression | 13 logs in the documented sweep; 0 crashes / exceptions | Parsing, detection, correlation, and aggregation completed on the tested files |

The **383-assertion development battery, 960-case corpus, parser fuzzing, and 13-log sweep are historical results** recorded in the project record; their original harnesses/data are not all included in the current public repository. Do not present them as tests that run on every push. The historical ReDoS tests cover only the specific patterns and inputs in that battery; they do not make user-supplied custom regexes safe or time-bounded.

The current repository CI runs `build.js --check`, the 31-check per-rule regression suite, seven Worker parity checks, detection smoke tests, and an optional accuracy script. The labeled accuracy dataset is not committed, so the accuracy step can skip. A green CI run therefore does not establish a fresh precision/recall result. The 960-case attack/evasion corpus is authored test data and is not a claim of 100% accuracy against unknown attacks.

## 6. Bugs found and fixes recorded

Testing on public log samples and adversarial inputs exposed issues that were then corrected. Examples from the full project record include:

| Issue found | Why it mattered | Fix recorded |
|---|---|---|
| CSV/formula-injection false positive | A broad arithmetic pattern treated dates such as \`2025-04-25\` as spreadsheet payloads and flagged 2,861 benign \`GET /index.html\` events | Tightened the rule to require a spreadsheet function or command |
| SSH brute-force under-correlation | 1,257 attempts produced only 17 correlated events because grouping by username fragmented password-spray activity and source-IP extraction was incomplete | Improved source-IP extraction and correlation; the record reports 1,190 attempts correlated across 32 IPs after the fix |
| Timestamp parsing gaps | Apache error-log ctime and HealthApp compact timestamps were not parsed, weakening timelines and time-window correlation | Added the missing timestamp formats and regression tests |
| Incident over-correlation | One cluster combined 615 events across 180 distinct IPs | Added a distinct-source hub guard to reduce unrelated-source merging |
| Incorrect MITRE mapping | 206 web referrers were incorrectly labelled as phishing email activity | Constrained phishing mapping to email context and added a web-referrer classification |
| Slow large-file processing | Detection normalization and repeated raw-event serialization were expensive | Cached per-event detection inputs; the record reports 50k-event total processing improving from about 24.5s to about 13s |
| Stale detection cache | Changes to custom rules or IOC lists could leave old cached detections visible on large files | Added cache invalidation on preference changes and case load |
| Untrusted log content in HTML | Attacker-controlled fields could create stored/DOM XSS risk when rendered | Hardened output escaping for text and HTML-attribute contexts |

The [complete project record](docs/PROJECT-RECORD.md) contains the larger issue log, before/after notes, and verification details.

## 7. Investigation workflow

When reviewing a dataset in CloudLog, the intended analyst workflow is:

1. Load a log file or select a sample.
2. Review the Summary and data-completeness notes.
3. Open the Investigate view and select an incident.
4. Check the underlying events, timestamps, entities, and the explanation for each verdict.
5. Use the Hunt view to filter by event ID, IP, user, source, severity, or time.
6. Review any custom-rule or IOC match against the raw source event.
7. Record the evidence-based disposition and recommended next steps.
8. Export an incident report or encrypted case where required.

CloudLog provides investigative leads. The analyst must verify them against the original source before taking response action.

## 8. Limitations and honest assessment

- CloudLog uses heuristics and known signatures. It can produce false positives and false negatives.
- The strongest test-corpus results come from authored or clean datasets and do not establish production accuracy.
- The public real-log validation covered a limited set of web, authentication, and operational logs.
- The GuardDuty comparison used sample findings and source labels as references; it does not prove live AWS monitoring.
- The project record states that the application and worker logic were Node-verified but that full real-browser verification was not completed during that test cycle.
- The custom rule engine matches action/raw event text; it is not a full SIEM query language or field-based correlation engine.
- The YARA implementation supports a string-rule subset only. Hex strings and PE modules are unsupported.
- The browser's local storage is not a central configuration store. Export settings for backup or reuse.
- Optional AI explanations and threat-intelligence enrichment can involve external services when enabled. The core local parsing and detection path does not require those services.
- CloudLog is not a streaming SIEM or EDR replacement.

## 9. Project documentation and source

The CloudLog documentation snapshot is included under [docs/](docs/README.md):

- [Analyst User Guide — workflow, custom rules, IOCs, YARA subset, saved cases, and privacy](docs/USER-GUIDE.md)
- [Engineering & Investigation Report — build, validation, defects, outcomes, and open gaps](docs/ENGINEERING-REPORT.md)
- [Complete Project Record — implementation, tests, bugs, and fixes](docs/PROJECT-RECORD.md)
- [Detection architecture and evaluation](docs/DETECTION.md)
- [Security model](docs/SECURITY.md)
- [Changelog](docs/CHANGELOG.md)

Canonical source and supporting material:

- [CloudLog source repository](https://github.com/praharshkumar23/CloudLog)
- [Original Project Record](https://github.com/praharshkumar23/CloudLog/blob/main/docs/PROJECT-RECORD.md)
- [Original Detection guide](https://github.com/praharshkumar23/CloudLog/blob/main/docs/DETECTION.md)
- [Original Security model](https://github.com/praharshkumar23/CloudLog/blob/main/SECURITY.md)
- [Related AWS GuardDuty / Splunk project](https://github.com/praharshkumar23/AWS-GuardDuty-Log-Analysis-using-Splunk)

## 10. Investigation report

[Read Investigation Report 012](reports/investigation-report.md) for the analyst's work, cloud-log cross-check, findings, bugs fixed, test results, and limitations.

---

**Project owner:** Praharsh Kumar  
**Project type:** Offline security log triage and investigation tool  
**Related portfolio:** [SOC Analyst Portfolio](../README.md)
