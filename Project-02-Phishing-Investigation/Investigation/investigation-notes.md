# Investigation Notes: Phishing Email Analysis

> Simulated training scenario — synthetic phishing sample.

## Purpose

This document explains *why* the sample email is suspicious and how each finding influenced the SOC Analyst's decision. It complements `Incident-Report.md`, which contains the formal report.

## Why is this email suspicious?

### 1. Lookalike sender domain

- **From:** `security-alert@microsoft-support-center.com`
- The domain `microsoft-support-center.com` is not an official Microsoft domain. Attackers use lookalike domains to impersonate trusted brands.
- **Impact:** Strong indicator of spoofing; raises suspicion immediately.

### 2. Reply-To mismatch

- **From:** `security-alert@microsoft-support-center.com`
- **Reply-To:** `attacker@mail-drop.ru`
- The Reply-To address points to a completely different domain (`mail-drop.ru`). Legitimate Microsoft emails would not use an unrelated Reply-To domain.
- **Impact:** Indicates the attacker wants replies to go to a controlled mailbox, not the spoofed sender.

### 3. Return-Path mismatch

- **Return-Path:** `bounce@mail-drop.ru`
- Return-Path differs from the From domain. This is common in spoofed emails where the envelope sender is different from the visible sender.
- **Impact:** Supports the assessment of spoofing.

### 4. Authentication failures

- **SPF:** fail
- **DKIM:** none
- **DMARC:** fail
- All three authentication checks failed. Legitimate Microsoft emails would typically pass SPF and DKIM and align with DMARC.
- **Impact:** Strong technical evidence of spoofing.

### 5. Urgency and credential lure

- **Subject:** "Urgent: Your account password expires today"
- **Body:** "Click below to verify your account immediately" + "Failure to verify will result in account suspension."
- The email uses urgency and fear of account suspension to pressure the user into clicking.
- **Impact:** Classic social engineering pattern.

### 6. Credential-harvesting URL

- **URL:** `http://microsoft-support-center.com/verify?user=victim@company.com`
- The URL uses the lookalike domain and includes the victim's email address as a parameter — typical of credential-harvesting pages.
- It uses `http://` (not HTTPS), which is suspicious for a security-related link.
- **Impact:** High-risk link; should be blocked.

### 7. Generic greeting

- **Greeting:** "Dear user"
- Legitimate Microsoft emails typically address the recipient by name.
- **Impact:** Common phishing indicator.

## How findings influenced the verdict

| Finding | Weight | Contribution to verdict |
|---------|--------|--------------------------|
| SPF/DKIM/DMARC failures | High | Confirms spoofing |
| Reply-To mismatch | High | Confirms spoofing intent |
| Lookalike domain | High | Confirms impersonation |
| Credential-harvesting URL | High | Confirms phishing objective |
| Urgency / generic greeting | Medium | Supports social engineering assessment |

**Verdict:** Phishing Confirmed — Credential Harvesting (confidence: High)

## What was NOT confirmed

- No evidence of user click or credential submission.
- URL reputation was **assessed** from structure and domain, not verified via live threat intelligence.
- `T1078` (Valid Accounts) is a **potential impact**, not a confirmed finding.
