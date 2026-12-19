# Project 01: SOC Analyst – Security Alert Investigation (Microsoft Sentinel)

## Objective
Investigate security alerts (e.g., suspicious login / brute force attempts) using KQL, classify verdicts (True Positive / False Positive), map to MITRE ATT&CK, and document findings.

## Environment
- Browser-based investigation using GitHub and sample authentication logs (no local heavy VM on 8GB RAM)
- KQL detection logic authored for Microsoft Sentinel / Log Analytics (`SecurityEvent` reference)
- Optional: live Azure / Log Analytics ingestion for dashboard screenshots

## MITRE ATT&CK
- **T1110 (Brute Force)** - Credential Access (repeated `4625` failures)
- **T1078 (Valid Accounts)** - Initial Access / Defense Evasion (`4624` success after failures)

## Deliverables
- [x] Dataset / sample logs
- [x] KQL queries
- [ ] Screenshots
- [x] Incident Report (`Incident-Report.md`)
