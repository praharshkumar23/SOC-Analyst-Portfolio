# Project 12 — CloudLog: Offline Security Log Triage and Investigation Tool

<div align="center">

[![Source Repository](https://img.shields.io/badge/Source-CloudLog-2563EB?style=for-the-badge&logo=github)](https://github.com/praharshkumar23/CloudLog)
[![Mode](https://img.shields.io/badge/Mode-Offline--first-16A34A?style=for-the-badge)]
[![Testing](https://img.shields.io/badge/Testing-383%2B_assertions-7C3AED?style=for-the-badge)]

**A local-first log triage assistant that parses, normalizes, detects, correlates, and explains security events.**

</div>

## 1. Project overview

CloudLog is a single-file, offline-first security log triage and investigation tool. It runs in a browser and helps an analyst perform an initial review of logs from different products without first moving those files to a server.

The tool detects the input format, normalizes fields into a common event model, applies deterministic and explainable detection rules, correlates related events into incidents, assigns investigation priority, and presents evidence and recommended next steps.

**Positioning:** CloudLog is an investigation assistant—not a SIEM, EDR, or replacement for analyst judgement. Its detections are heuristic and require validation against source systems.

- **Project source:** [praharshkumar23/CloudLog](https://github.com/praharshkumar23/CloudLog)
- **Full project record:** [docs/PROJECT-RECORD.md](https://github.com/praharshkumar23/CloudLog/blob/main/docs/PROJECT-RECORD.md)
- **Detection architecture and measured results:** [docs/DETECTION.md](https://github.com/praharshkumar23/CloudLog/blob/main/docs/DETECTION.md)
- **Security model:** [SECURITY.md](https://github.com/praharshkumar23/CloudLog/blob/main/SECURITY.md)
- **Project summary PDF:** [CloudLog-Summary.pdf](https://github.com/praharshkumar23/CloudLog/blob/main/docs/CloudLog-Summary.pdf)

## 2. What I built

The application is delivered as a self-contained `index.html`, with modular JavaScript source under `src/`. It is designed to run locally from `file://` without a required server or third-party runtime dependency.

### Input parsing and normalization

The project record documents support for:

- JSON and NDJSON.
- CSV and TSV.
- Syslog (BSD and RFC5424), CEF, Apache/CLF, and logfmt/key-value.
- Native handling for AWS GuardDuty, Zeek, Windows/Sysmon, and SIEM exports such as Splunk, Wazuh, and Sentinel.
- Classic libpcap `.pcap` / `.cap` parsing.

Source-specific fields are mapped to a common event structure so that events can be searched and correlated across formats.

### Detection and investigation capabilities

### Analyst-specific customization: bring your own rules and IOCs

CloudLog includes optional controls that let each analyst tune triage for their own environment instead of relying only on the built-in detections.

- **Custom detection rules:** Add a named keyword or regular-expression rule, choose its severity, test it against the currently loaded events, then save it. Rules can be edited by removing and recreating them.
- **IOC blocklist:** Import known-bad IP addresses, domains, URLs, or file hashes. Matching events are surfaced as known-bad IOC matches.
- **Allowlist:** Add trusted IPs, users/actors, domains, URLs, or hashes to mark known-good activity and reduce avoidable noise.
- **YARA-subset rules:** Add supported string/regular-expression rules and conditions. This is a limited YARA-style subset, not a full YARA engine.
- **Reuse settings:** Custom rules, blocklist entries, allowlist entries, and related analyst preferences are saved locally in the browser. The preferences can also be exported and imported as JSON for reuse.

After a rule or list is changed, CloudLog invalidates its detection cache and reevaluates the loaded events. This makes the tool adaptable to different networks, log sources, and SOC requirements.

These are **analyst-managed options**, not automatic learning. The analyst remains responsible for validating rule logic, indicator provenance, severity, and false-positive behaviour before relying on the results.

- Deterministic, explainable rule-based detection mapped to MITRE ATT&CK.
- Raw web-payload signatures and normalization intended to identify common encoding/evasion variants.
- Correlation using IPs, accounts, hashes, domains, process GUIDs, logon IDs, and session IDs when those fields exist.
- Incident priority, confidence, risk, counter-evidence, and suggested next steps.
- Timeline and attack-chain views, an evidence graph, and event/incident drill-down.
- Hunt filters and CSV/JSON export.
- Optional AI-generated explanations and optional threat-intelligence enrichment. These are opt-in extensions; the local detection engine does not depend on them.
- Case management and AES-256-GCM encrypted case export.

## 3. Cloud-log validation: AWS GuardDuty findings

The CloudLog project record documents a cross-validation against **2,000 sample AWS GuardDuty findings** associated with the separate [AWS GuardDuty Log Analysis using Splunk project](https://github.com/praharshkumar23/AWS-GuardDuty-Log-Analysis-using-Splunk).

This was a sample-data validation of the GuardDuty parser and mapping logic. It was **not** a live AWS account deployment, live CloudTrail monitoring, or a production cloud incident.

| Validation area | Recorded result |
|---|---|
| Source-IP extraction | Exact match with the Splunk field `service.action.remoteIpDetails.ipAddressV4` for 2,000/2,000 findings |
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

The initial cross-check showed that some categories were detected by source severity but did not yet map to a specific technique. The GuardDuty taxonomy mapping was added and gated on the GuardDuty `type` field. The project record reports that six regression tests were added for this mapping.

> **Interpretation:** The GuardDuty source's own `type` and `severity` fields were used as validation references, and CloudLog's rules partly consume those fields. The 2,000/2,000 result therefore demonstrates parsing consistency and agreement with the source labels; it is not an independent measurement of real-world detection accuracy.

## 4. What I tested

The source project records multiple test layers:

| Test area | Recorded result | What it demonstrates |
|---|---:|---|
| Unit / format / coverage / OWASP checks | Approximately 383 assertions documented | Regression and functional coverage |
| Attack and evasion corpus | 960/960 in the final documented iteration | Consistency on the authored test corpus |
| Per-rule regression | 31/31 checks | Positive samples fire and negative samples remain quiet across 14 rule families |
| Parser fuzzing | 653 adversarial inputs and 16 detection-path ReDoS cases; 0 crashes, hangs, or ReDoS observed | Robustness against the tested malformed and adversarial inputs |
| Web Worker parity | 7 checks | Worker output matched the synchronous engine in the Node-based test harness |
| Multi-log regression | 13 logs in the documented sweep; 0 crashes / exceptions | Parsing, detection, correlation, and aggregation completed on the tested files |

The 960-case attack/evasion corpus is authored test data. Its result is a regression-coverage figure, not a claim of 100% accuracy against unknown attacks.

## 5. Bugs and investigation findings from development

Testing on public log samples and adversarial inputs exposed issues that were then corrected. Examples recorded in the project log include:

| Issue found | Why it mattered | Change recorded |
|---|---|---|
| CSV/formula-injection false positive | A broad arithmetic pattern treated dates such as `2025-04-25` as spreadsheet payloads and flagged 2,861 benign `GET /index.html` events | Tightened the rule to require a spreadsheet function or command |
| SSH brute-force under-correlation | 1,257 attempts produced only 17 correlated events because grouping by username fragmented password-spray activity and source IP extraction was incomplete | Improved source-IP extraction and correlation; the record reports 1,190 attempts correlated across 32 IPs after the fix |
| Timestamp parsing gaps | Apache error-log ctime and HealthApp compact timestamps were not being parsed, weakening timelines and time-window correlation | Added the missing timestamp formats and regression tests |
| Incident over-correlation | One cluster combined 615 events across 180 distinct IPs | Added a distinct-source hub guard to reduce unrelated-source merging |
| Incorrect web-referrer technique mapping | Web referrers were incorrectly labelled as phishing email activity | Constrained the phishing mapping to email context and added a web-referrer classification |
| Slow large-file processing | Detection normalization and repeated raw-event serialization were expensive | Cached per-event detection inputs; the record reports 50k-event total processing improving from about 24.5s to about 13s |
| Stale detection cache | Updating analyst rules or IOC lists could leave cached results outdated on large files | Added cache invalidation on preference changes and case load |
| Untrusted log content in HTML | Attacker-controlled fields could create stored/DOM XSS risk when rendered | Hardened output escaping for text and HTML-attribute contexts |

The [complete project record](https://github.com/praharshkumar23/CloudLog/blob/main/docs/PROJECT-RECORD.md) contains the larger bug log, before/after notes, and verification details.

## 6. Security design and data handling

- The core parsing and detection path is local-first and does not need to upload log files to a remote server.
- Optional AI explanation and threat-intelligence enrichment require explicit configuration and can involve external requests.
- The project uses output encoding for untrusted log content rendered in the UI.
- Saved case files can be encrypted with AES-256-GCM, with key derivation documented in [SECURITY.md](https://github.com/praharshkumar23/CloudLog/blob/main/SECURITY.md).
- The client-side lock screen is documented as a deterrent, not tamper-proof access control.

## 7. Limitations and honest assessment

- CloudLog uses heuristics and known signatures. It can produce false positives and false negatives.
- The strongest test-corpus results come from authored or clean datasets and do not establish production accuracy.
- The public real-log validation covered a limited set of web, authentication, and operational logs.
- The GuardDuty comparison used sample findings and source labels as reference values; it does not prove live AWS monitoring.
- The project record states that the application and worker plumbing were Node-verified but not fully verified in a real browser during that test cycle.
- CloudLog is not a streaming SIEM or EDR replacement. An analyst must validate findings against original systems and telemetry.

## 8. Repository structure and further reading

The source repository contains:

- `index.html` — the single-file deployable application.
- `src/` — modular JavaScript source.
- `tests/` — detection, regression, worker, and accuracy-evaluation scripts.
- `docs/PROJECT-RECORD.md` — detailed development, testing, bugs found, and fixes.
- `docs/DETECTION.md` — detection architecture, evaluation methodology, and limitations.
- `SECURITY.md` — security model and threat assumptions.
- `THREAT-INTEL-SETUP.md` — optional enrichment proxy setup.

## 9. Investigation report

[Read Investigation Report 012](reports/investigation-report.md) for the build and validation work, cloud-log cross-check, bugs found and fixed, test results, and limitations.

## 10. Project links

- [Open CloudLog source repository](https://github.com/praharshkumar23/CloudLog)
- [Read the complete project record](https://github.com/praharshkumar23/CloudLog/blob/main/docs/PROJECT-RECORD.md)
- [Read detection capabilities and evaluation](https://github.com/praharshkumar23/CloudLog/blob/main/docs/DETECTION.md)
- [Read the security model](https://github.com/praharshkumar23/CloudLog/blob/main/SECURITY.md)
- [View the related AWS GuardDuty / Splunk project](https://github.com/praharshkumar23/AWS-GuardDuty-Log-Analysis-using-Splunk)

---

**Project owner:** Praharsh Kumar  
**Project type:** Offline security log triage and investigation tool  
**Related portfolio:** [SOC Analyst Portfolio](../README.md)
