# Incident Report - INC-001

- **Incident Type:** Brute-Force Attempt Followed by Successful Logon
- **Severity:** High (Possible account takeover: data breach unconfirmed)
- **Detection Source:** Sample Windows Authentication Logs / SIEM Logic
- **Primary Suspect IP:** 185.220.101.4 (DE)
- **Affected Accounts:** `admin` (primary), `svc_backup` (secondary / investigate)
- **MITRE ATT&CK:** T1110 (Brute Force), T1078 (Valid Accounts)
- **Verdict:** True Positive (Requires containment & verification)

## Investigation Summary
- Multiple failed logon attempts (`EventID 4625`) occurred on `admin` from `185.220.101.4`, followed shortly by a successful logon (`EventID 4624`) from the same IP.
- `svc_backup` (`10.0.0.15`, INTERNAL) recorded a failed logon (`4625`), which requires verification to rule out misconfiguration or lateral movement.

## Recommended Actions
1. Disable or force password reset and revoke active sessions for `admin`.
2. Block `185.220.101.4` at firewall / Conditional Access and check sign-in/audit logs for data access or exfiltration.
3. Audit `svc_backup` scheduled tasks, service credentials, and host logs.
