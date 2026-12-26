# KQL Detection Queries

> Simulated training scenario. Queries are written for Microsoft Sentinel `EmailEvents` table schema.

## Query Categories

### Behaviour-Based Detection

**File:** `phishing-detection.kql`

Detects suspicious email patterns without hardcoded domains:
- Phishing threat type or urgency keywords in subject
- Reply-To mismatch (including empty Reply-To handling)
- Lookalike sender domains containing brand-related keywords
- Excludes legitimate `microsoft.com` domains

### IOC-Based Detection

**File:** `phishing-sender-ip.kql`

Detects emails from known malicious sender IPs using a dynamic list. Easy to update when new IOCs are identified.

## Testing Status

- Query logic was **reviewed against the synthetic `EmailEvents` schema** and the sample `.eml` IOC set.
- Queries were **not executed in a live Microsoft Sentinel tenant** (no tenant available in this training setup).
- Before production use, validate queries against real `EmailEvents` data and adjust field names if schema differs.

## Notes

- `ReplyToAddress` may be empty in some email events; the behaviour query handles this with `iff(isempty(...))`.
- Hardcoded IOC list is intentional for the IOC-based query; behaviour-based query avoids hardcoded domains.
- `T1566.001` (Spearphishing Attachment) is not used because the sample email contains a URL, not an attachment.
