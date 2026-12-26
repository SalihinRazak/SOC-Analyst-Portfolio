# Investigation Notes: Phishing Email Analysis

> Simulated training scenario — synthetic phishing sample.

## Purpose

This document explains *why* the sample email is suspicious and how each finding influenced the SOC Analyst's decision. It complements `Incident-Report.md`, which contains the formal report.

## Why is this email suspicious?

### 1. Lookalike sender domain

- **From:** `security-alert@microsoft-support-center.com`
- The domain `microsoft-support-center.com` is not an official Microsoft domain. Attackers use lookalike domains to impersonate trusted brands.
- **Assessment:** Strongly indicates potential spoofing and email impersonation.

### 2. Reply-To mismatch

- **From:** `security-alert@microsoft-support-center.com`
- **Reply-To:** `attacker@mail-drop.ru`
- The Reply-To address points to a completely different domain (`mail-drop.ru`). Legitimate Microsoft emails would not use an unrelated Reply-To domain.
- **Assessment:** Supports the assessment of spoofing intent. The attacker likely wants replies directed to a controlled mailbox.

### 3. Return-Path mismatch

- **Return-Path:** `bounce@mail-drop.ru`
- Return-Path differs from the From domain. This is common in spoofed emails where the envelope sender is different from the visible sender.
- **Assessment:** Consistent with a spoofed email; supports the assessment of impersonation.

### 4. Authentication results

- **SPF:** fail
- **DKIM:** none — no DKIM signature was present in the sample
- **DMARC:** fail
- SPF and DMARC authentication checks failed. No DKIM signature was present in the sample.
- **Assessment:** SPF and DMARC failures strongly indicate potential spoofing. The absence of DKIM means no cryptographic signature was available to validate the sender.
- Legitimate Microsoft emails would typically pass SPF and DKIM and align with DMARC.

### 5. Urgency and credential lure

- **Subject:** "Urgent: Your account password expires today"
- **Body:** "Click below to verify your account immediately" + "Failure to verify will result in account suspension."
- The email uses urgency and fear of account suspension to pressure the user into clicking.
- **Assessment:** Classic social engineering pattern; consistent with a phishing attempt.

### 6. Credential-harvesting URL

- **URL:** `http://microsoft-support-center.com/verify?user=victim@company.com`
- The URL uses the lookalike domain and includes the victim's email address as a parameter — typical of credential-harvesting pages.
- It uses `http://` (not HTTPS), which is suspicious for a security-related link.
- **Assessment:** High-risk link; should be blocked.

### 7. Generic greeting

- **Greeting:** "Dear user"
- Legitimate Microsoft emails typically address the recipient by name.
- **Assessment:** Common phishing indicator; supports the assessment.

## How findings influenced the verdict

| Finding | Weight | Contribution to verdict |
|---------|--------|--------------------------|
| SPF/DMARC failures | High | Strongly indicates potential spoofing |
| Reply-To mismatch | High | Supports the assessment of spoofing intent |
| Lookalike domain | High | Supports the assessment of impersonation |
| Credential-harvesting URL | High | Consistent with phishing objective |
| Urgency / generic greeting | Medium | Supports social engineering assessment |

**Verdict:** Phishing Confirmed — Credential Harvesting (confidence: High)

> Note: The verdict is an analyst assessment based on the totality of observed evidence, not a single deterministic indicator.

## What was NOT confirmed

- No evidence of user click or credential submission.
- URL reputation was **assessed** from structure and domain, not verified via live threat intelligence.
- `T1078` (Valid Accounts) is a **potential impact**, not a confirmed finding.
