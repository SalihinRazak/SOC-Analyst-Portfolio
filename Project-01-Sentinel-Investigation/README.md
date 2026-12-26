# Project 01: SOC Analyst – Security Alert Investigation (Microsoft Sentinel)

## Objective
Investigate suspicious authentication activity (brute-force attempt followed by successful logon) using KQL, classify the verdict based on available evidence, map to MITRE ATT&CK, and document findings and next steps.

## Environment
- Browser-based investigation using GitHub and sample authentication logs (no local heavy VM on 8GB RAM)
- KQL detection logic authored for Microsoft Sentinel / Log Analytics (`SecurityEvent` reference)
- Validation: logic validated against sample CSV; not executed in a live tenant

## MITRE ATT&CK
- **T1110 (Brute Force)** — Credential Access (repeated `4625` failures)
- **T1078 (Valid Accounts)** — Initial Access / Defense Evasion (`4624` success after failures)

## Investigation Methodology
| Stage | What was done |
|---|---|
| 1. Objective | Detect failed-then-success logon pattern from same account/IP |
| 2. Data Collection | Sample Windows authentication logs (`Dataset/sample-auth-logs.csv`) |
| 3. Detection | KQL query correlating `4625` → `4624` within 5-minute window |
| 4. Analysis | Timeline review, account/IP correlation, threshold check |
| 5. MITRE Mapping | T1110 Brute Force, T1078 Valid Accounts |
| 6. Findings | Suspicious pattern identified; not confirmed malicious |
| 7. Recommendations | Verify with user, block IP, audit service account, check lateral movement |

## KQL Query Explanation
| Item | Explanation |
|---|---|
| Query objective | Detect brute-force attempts followed by successful logon |
| Data source | `SecurityEvent` |
| Event ID 4625 | Failed logon |
| Event ID 4624 | Successful logon |
| Threshold | >= 3 failed attempts |
| Time window | 5 minutes between last failure and first success |
| Expected output | Account + IP pairs matching pattern |
| Limitations | False positives from password resets, service accounts, authorized tests |
| Validation | Logic validated against sample CSV; not run in live tenant |

## Deliverables
- [x] Dataset: `Dataset/sample-auth-logs.csv`
- [x] Queries: `Queries/Failed-Then-Success-Logon.kql`
- [x] Screenshots: `Screenshots/01-auth-log-triage.png`
- [x] Incident Report: `Reports/Incident-Report.md`