# SOC Analyst Portfolio

Aspiring SOC Analyst | IT Support Specialist | CompTIA Security+

## About Me
I'm building a practical SOC Analyst portfolio documenting SIEM investigations, KQL detection logic, MITRE ATT&CK mapping, and incident reporting. My focus is on log triage, detection engineering, and clear investigation documentation — grounded in evidence, not assumptions.

## Technical Skills
- **SIEM:** Microsoft Sentinel
- **Query Language:** KQL (Kusto Query Language)
- **Log Analysis:** Windows Security Event Logs (4625, 4624)
- **Frameworks:** MITRE ATT&CK
- **Email Security:** SPF, DKIM, DMARC analysis, phishing header investigation
- **Documentation:** Incident reports, investigation timelines, verdict rationale

## Tools & Technologies
Microsoft Sentinel · KQL · Windows Event Logs · MITRE ATT&CK · GitHub

## Projects
1. **[Project 01: Security Alert Investigation (Microsoft Sentinel)](./Project-01-Sentinel-Investigation/)**
   - Focus: Brute-force detection (`4625`) followed by successful logon (`4624`), triage board screenshot, KQL reference, and `INC-001` report.
   - Verdict: Suspicious — Requires Further Investigation (confidence: Medium)
   - MITRE ATT&CK: `T1110` (Brute Force), `T1078` (Valid Accounts)

2. **[Project 02: Phishing Email Investigation](./Project-02-Phishing-Investigation/)**
   - Focus: Phishing email header analysis, IOC extraction, SPF/DKIM/DMARC validation, MITRE ATT&CK mapping, and Sentinel KQL detection.
   - Verdict: Phishing Confirmed — Credential Harvesting (confidence: High)
   - MITRE ATT&CK: `T1566.001` (Spearphishing Attachment), `T1566.002` (Spearphishing Link), `T1078` (Valid Accounts)

## Certifications
- CompTIA Security+

## Learning Roadmap
- ~~Project 02: Phishing Email Investigation~~ ✅ Completed
- Project 03: Windows Event Log Analysis
- SC-200 (Microsoft Security Operations Analyst) — in progress

## Notes
- No sensitive, personal, or employer-confidential data is uploaded.
- Workflows are adapted for a browser-based setup without heavy local VMs.
