# SOC-Alert-Investigation

A collection of simulated SOC alert triage and incident response case reports documenting my investigation workflow—evidence collection, log analysis, timeline reconstruction, IOC enrichment, MITRE ATT&CK mapping, and containment actions.

**Current Case Count:** 1

## Case Index

| Case ID | Alert Name | Severity | Verdict | Report |
| :--- | :--- | :--- | :--- | :--- |
| 001 | SOC335 - CVE-2024-49138 Exploitation Detected | Medium | True Positive | [View Report](cases/001-cve-2024-49138-exploitation.md) |

## Investigation Methodology

Each case report follows a consistent L1/L2 triage structure:
1. **Executive Summary** — Concise overview of what happened and the final verdict.
2. **Alert Details** — Rule name, severity, affected host/user, and source/destination metadata.
3. **Investigation Steps & Timeline** — Chronological breakdown of events across endpoint, network, and proxy logs.
4. **IOCs & Enrichment** — Defanged URLs, IPs, and file hashes with reputation findings.
5. **MITRE ATT&CK Mapping** — Relevant tactics and techniques observed in the evidence.
6. **Containment & Lessons Learned** — Actions taken and detection/process improvements.

---
*Note: All reports are written in my own words based on lab analysis, with no platform answer keys or proprietary screenshots included.*
