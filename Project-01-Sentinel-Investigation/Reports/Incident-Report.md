# Incident Report - INC-001

- **Incident Type:** Brute-Force Attempt Followed by Successful Logon
- **Severity:** High (Possible account takeover: data breach unconfirmed)
- **Detection Source:** Sample Windows Authentication Logs / SIEM Logic
- **Primary Suspect IP:** `185.220.101.4` (DE)
- **Affected Accounts:** `admin` (primary), `svc_backup` (secondary / investigate)
- **MITRE ATT&CK:** T1110 (Brute Force), T1078 (Valid Accounts)
- **Verdict:** Suspicious — Requires Further Investigation
- **Confidence Level:** Medium

## Rationale

Multiple failed logon attempts (`EventID 4625`) followed by a successful logon (`EventID 4624`) from the same external IP is consistent with a brute-force attempt that succeeded. However, the sample dataset is small and does not independently confirm malicious intent (no endpoint telemetry, no corroborating alerts, no user confirmation). The pattern is therefore classified as **suspicious**, not confirmed malicious.

## Investigation Summary

- Multiple failed logon attempts (`EventID 4625`) occurred on `admin` from `185.220.101.4`, followed shortly by a successful logon (`EventID 4624`) from the same IP.
- `svc_backup` (`10.0.0.15`, INTERNAL) recorded a failed logon (`4625`), which requires verification to rule out misconfiguration or lateral movement.

## Timeline of Events

| Time (UTC) | Event ID | Account | Source IP | Description |
|---|---|---|---|---|
| 2026-12-19T01:11:01Z | 4625 | `admin` | `185.220.101.4` | Multiple failed logon attempts |
| 2026-12-19T01:11:19Z | 4624 | `admin` | `185.220.101.4` | Successful logon following failures |
| 2026-12-19T02:15:40Z | 4625 | `svc_backup` | `10.0.0.15` | Failed logon (internal) |


## Alternative Explanations

- User forgot password and retried multiple times before succeeding.
- Misconfigured service account with stale credentials.
- Authorized penetration test or red-team activity (no evidence in dataset).

## Investigation Limitations

- Sample dataset only; not from a live tenant.
- No endpoint, network, or authentication logs beyond Event IDs 4625/4624.
- No user/asset context available to confirm or refute malicious intent.

## Recommended Actions

1. Disable or force password reset and revoke active sessions for `admin`.
2. Block `185.220.101.4` at firewall / Conditional Access and check sign-in/audit logs for data access or exfiltration.
3. Audit `svc_backup` scheduled tasks, service credentials, and host logs.
4. Confirm with the account owner whether the successful logon was legitimate.
5. Check for lateral movement (4624 Type 3/10) from the same IP after success.
6. Enrich `185.220.101.4` with threat intelligence.