# Project 02: Phishing Email Investigation

## Objective

Investigate a reported phishing email impersonating Microsoft 365 Security, extract IOCs, map to MITRE ATT&CK, and build detection queries in Microsoft Sentinel.

## Environment

- Microsoft Sentinel (Log Analytics Workspace)
- Email gateway logs (`EmailEvents` table)
- Git Bash / VS Code
- Sample `.eml` file (synthetic, realistic)

## Scenario

A user reported an email claiming their password would expire today. The email directed them to a credential-harvesting URL. The investigation confirmed SPF/DKIM/DMARC failures, a Reply-To mismatch, and a lookalike domain.

## Key IOCs

| Type | Value |
|------|-------|
| Sender | security-alert@microsoft-support-center.com |
| Reply-To | attacker@mail-drop.ru |
| Sender IP | 185.220.101.4 |
| URL | http://microsoft-support-center.com/verify?user=victim@company.com |
| Auth | SPF=fail, DKIM=none, DMARC=fail |

## MITRE ATT&CK

- T1566.001 — Phishing: Spearphishing Attachment
- T1566.002 — Phishing: Spearphishing Link
- T1078 — Valid Accounts

## Detection Queries

- `KQL-Queries/phishing-detection.kql` — detects phishing emails with auth failures and Reply-To mismatch
- `KQL-Queries/phishing-sender-ip.kql` — detects emails from known malicious IP

## Findings

- Email is a credential phishing attempt.
- No evidence of successful credential compromise.
- User reported quickly — good security awareness.

## Lessons Learned

- SPF/DKIM/DMARC failures are strong early indicators.
- Reply-To mismatch is a reliable phishing signal.
- Lookalike domains (e.g., `microsoft-support-center.com`) are common.
- User reporting is effective.

## Files

- `Incident-Report.md` — full investigation report
- `IOCs/iocs.md` — indicators of compromise
- `Samples/sample-phishing.eml` — sample email used for analysis
- `KQL-Queries/` — Sentinel detection queries
