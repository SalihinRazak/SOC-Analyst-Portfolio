# Indicators of Compromise (IOCs)

> Simulated training scenario — synthetic phishing sample.

## Email Indicators

| Type | Value | Notes |
|------|-------|-------|
| Sender Address | security-alert@microsoft-support-center.com | Spoofed Microsoft branding |
| Reply-To | attacker@mail-drop.ru | Mismatch with From address |
| Return-Path | bounce@mail-drop.ru | Different domain from From |
| Subject | Urgent: Your account password expires today | Urgency / credential lure |
| Message-ID | <20261219011101.abc123@microsoft-support-center.com> | Tracking ID |

## Network Indicators

| Type | Value | Notes |
|------|-------|-------|
| Sender IP | 185.220.101.4 | HELO mail-drop.ru |
| Domain | microsoft-support-center.com | Lookalike domain |
| Domain | mail-drop.ru | Reply-To / Return-Path domain |
| URL | http://microsoft-support-center.com/verify?user=victim@company.com | Credential phishing URL |

## Authentication Results

- SPF: fail
- DKIM: none
- DMARC: fail

## MITRE ATT&CK Mapping

| Technique | ID | Status |
|-----------|----|--------|
| Phishing: Spearphishing Link | T1566.002 | Confirmed (observed) |
| Valid Accounts | T1078 | Potential impact (not confirmed) |

> Note: `T1566.001` (Spearphishing Attachment) is **not** applicable because the sample uses a URL, not an attachment.
