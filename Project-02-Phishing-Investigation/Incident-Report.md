# Incident Report: Phishing Email Investigation

## Executive Summary

A suspicious email impersonating Microsoft 365 Security was reported by a user on 19 December 2026. The email claimed the recipient's password would expire and directed them to a credential-harvesting URL. Analysis confirmed SPF, DKIM, and DMARC failures, a mismatch between the From and Reply-To domains, and a lookalike domain. The email is classified as a phishing attempt (credential harvesting) and was blocked/quarantined. No evidence of successful credential compromise was found at time of investigation.

## Incident Metadata

| Field | Value |
|-------|-------|
| Incident ID | INC-2026-12-19-001 |
| Date Detected | 2026-12-19 01:11:01 UTC |
| Analyst | Salihin Razak |
| Severity | Medium |
| Status | Closed – Phishing Confirmed |
| Source | User report / Email gateway alert |

## Timeline

| Time (UTC) | Event |
|------------|-------|
| 2026-12-19 01:11:01 | Phishing email received by victim@company.com |
| 2026-12-19 01:15:00 | User reported email as suspicious |
| 2026-12-19 01:20:00 | Analyst began header and IOC analysis |
| 2026-12-19 01:35:00 | SPF/DKIM/DMARC failures confirmed |
| 2026-12-19 01:45:00 | URL and sender IP identified as malicious |
| 2026-12-19 02:00:00 | Email quarantined, user notified, incident closed |

## Analysis

### Email Header Analysis

- **From:** `security-alert@microsoft-support-center.com` — lookalike domain, not Microsoft.
- **Reply-To:** `attacker@mail-drop.ru` — mismatch with From address.
- **Return-Path:** `bounce@mail-drop.ru` — different domain from From.
- **Received:** HELO `mail-drop.ru`, sender IP `185.220.101.4`.
- **Authentication-Results:** SPF=fail, DKIM=none, DMARC=fail.

### Content Analysis

- Subject uses urgency: "Urgent: Your account password expires today".
- Body contains a credential-harvesting link: `http://microsoft-support-center.com/verify?user=victim@company.com`.
- Generic greeting ("Dear user") — common phishing indicator.

### Threat Assessment

The email is a credential phishing attempt. If a user clicked the link and entered credentials, the attacker could gain access to the account (T1078). No evidence of click or credential submission was found.

## MITRE ATT&CK Mapping

| Technique | ID | Description |
|-----------|----|-------------|
| Phishing: Spearphishing Attachment | T1566.001 | Lure email with urgent subject |
| Phishing: Spearphishing Link | T1566.002 | Credential-harvesting URL |
| Valid Accounts | T1078 | Potential credential compromise |

## Recommendations

1. Block sender domain `microsoft-support-center.com` and `mail-drop.ru` at the email gateway.
2. Block sender IP `185.220.101.4` at the firewall/proxy.
3. Enforce DMARC reject policy for the organization's domains.
4. Conduct phishing awareness training for the user.
5. Monitor authentication logs for `victim@company.com` for 7 days.
6. Add detection rule for lookalike Microsoft domains in Sentinel.

## Lessons Learned

- SPF/DKIM/DMARC failures are strong early indicators of spoofing.
- Reply-To mismatch is a reliable phishing signal.
- User reporting works — the email was reported quickly.
