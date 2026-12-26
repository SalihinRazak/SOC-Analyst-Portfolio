# Incident Report: Phishing Email Investigation

> **Note:** This is a simulated training investigation using a synthetic phishing sample. No real organization, user, or employer data is involved.

## Executive Summary

A suspicious email impersonating Microsoft 365 Security was reported by a user on 19 December 2026 (simulated). The email claimed the recipient's password would expire and directed them to a credential-harvesting URL. Analysis confirmed SPF, DKIM, and DMARC failures, a mismatch between the From and Reply-To domains, and a lookalike domain. The email is assessed as a phishing attempt (credential harvesting) and was quarantined. No evidence of successful credential compromise was found at time of investigation.

## Incident Metadata

| Field | Value |
|-------|-------|
| Incident ID | INC-2026-12-19-001 (simulated) |
| Date Detected | 2026-12-19 01:11:01 UTC (simulated) |
| Analyst | Salihin Razak |
| Severity | Medium |
| Status | Closed – Phishing Confirmed |
| Source | User report / Email gateway alert (simulated) |

## Timeline (Simulated Investigation)

| Time (UTC) | Event | Source / Evidence |
|------------|-------|-------------------|
| 2026-12-19 01:11:01 | Phishing email received by victim@company.com | Sample `.eml` header |
| 2026-12-19 01:15:00 | User reported email as suspicious | Simulated user report |
| 2026-12-19 01:20:00 | Analyst began header and IOC analysis | `Investigation/investigation-notes.md` |
| 2026-12-19 01:35:00 | SPF/DKIM/DMARC failures confirmed | `Authentication-Results` header |
| 2026-12-19 01:45:00 | URL and sender IP identified as suspicious | Header analysis + IOC extraction |
| 2026-12-19 02:00:00 | Email quarantined, user notified, incident closed | Simulated SOC action |

## Analysis

### Observed Evidence (from sample `.eml`)

- **From:** `security-alert@microsoft-support-center.com` — lookalike domain, not Microsoft.
- **Reply-To:** `attacker@mail-drop.ru` — mismatch with From address.
- **Return-Path:** `bounce@mail-drop.ru` — different domain from From.
- **Received:** HELO `mail-drop.ru`, sender IP `185.220.101.4`.
- **Authentication-Results:** SPF=fail, DKIM=none, DMARC=fail.
- **Subject:** "Urgent: Your account password expires today" — urgency lure.
- **Body:** credential-harvesting link `http://microsoft-support-center.com/verify?user=victim@company.com`.
- **Greeting:** generic ("Dear user") — common phishing indicator.

### Analyst Assessment

- The email is **assessed as** a credential phishing attempt based on the observed evidence above.
- The lookalike domain and Reply-To mismatch are strong indicators of spoofing.
- The URL is **assessed as** suspicious based on domain reputation and structure; no live threat-intelligence lookup was performed in this simulated scenario.
- **No evidence** of user click or credential submission was found in the available sample data.
- `T1078` (Valid Accounts) is listed as **potential impact**, not a confirmed finding.

### Confirmed vs. Assumed

| Item | Status |
|------|--------|
| SPF/DKIM/DMARC failures | Confirmed (header) |
| Reply-To mismatch | Confirmed (header) |
| Lookalike domain | Confirmed (header) |
| Credential-harvesting intent | Assessed (analyst judgment) |
| Successful credential compromise | Not observed / unconfirmed |
| URL malicious reputation | Assessed, not verified via live TI |

## MITRE ATT&CK Mapping

| Technique | ID | Description | Status |
|-----------|----|-------------|--------|
| Phishing: Spearphishing Link | T1566.002 | Credential-harvesting URL in email body | Confirmed (observed) |
| Valid Accounts | T1078 | Potential credential compromise | Potential impact (not confirmed) |

> `T1566.001` (Spearphishing Attachment) is **not applicable** — the sample uses a URL, not an attachment.

## Supporting Evidence

| Investigation Step | Evidence Location |
|--------------------|-------------------|
| Email header analysis | `Samples/sample-phishing.eml` |
| Detailed suspicious indicators | `Investigation/investigation-notes.md` |
| IOC extraction | `IOCs/iocs.md` |
| Behaviour-based detection query | `KQL-Queries/phishing-detection.kql` |
| IOC-based detection query | `KQL-Queries/phishing-sender-ip.kql` |
| KQL testing notes | `KQL-Queries/README.md` |
| Screenshots | `Evidence/screenshots/` (to be populated) |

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
- Lookalike domains (e.g., `microsoft-support-center.com`) are common.
- User reporting is effective.
- SOC reports must distinguish observed evidence from analyst assessment.
