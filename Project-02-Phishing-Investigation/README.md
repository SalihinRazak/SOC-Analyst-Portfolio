# Project 02: Phishing Email Investigation

> Simulated training investigation using a synthetic phishing sample.

## Objective

Investigate a reported phishing email impersonating Microsoft 365 Security, extract IOCs, map to MITRE ATT&CK, and build detection queries in Microsoft Sentinel.

## Environment

- Microsoft Sentinel (Log Analytics Workspace) — query logic reference
- Email gateway logs (`EmailEvents` table) — schema reference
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

- `T1566.002` — Phishing: Spearphishing Link (confirmed, observed)
- `T1078` — Valid Accounts (potential impact, not confirmed)

> `T1566.001` (Spearphishing Attachment) is not applicable — the sample uses a URL, not an attachment.

## Detection Queries

- `KQL-Queries/phishing-detection.kql` — behaviour-based detection (auth failures, Reply-To mismatch, lookalike domain)
- `KQL-Queries/phishing-sender-ip.kql` — IOC-based detection (known malicious sender IP)
- See `KQL-Queries/README.md` for testing status and notes.

## Findings

- Email is assessed as a credential phishing attempt.
- No evidence of successful credential compromise.
- User reported quickly — good security awareness.

## Lessons Learned

- SPF/DKIM/DMARC failures are strong early indicators.
- Reply-To mismatch is a reliable phishing signal.
- Lookalike domains (e.g., `microsoft-support-center.com`) are common.
- User reporting is effective.
- SOC reports must separate observed evidence from analyst assessment.

## Files

- `Incident-Report.md` — full investigation report
- `Investigation/investigation-notes.md` — detailed "why suspicious" analysis
- `IOCs/iocs.md` — indicators of compromise
- `Samples/sample-phishing.eml` — sample email used for analysis
- `KQL-Queries/` — Sentinel detection queries + README
- `Evidence/screenshots/` — evidence screenshots (to be populated)
