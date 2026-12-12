# Detection Rules

## Detection Objective

Detect suspicious emails that promote crypto-wallet browser extensions while
using mismatched sender domains, failed authentication, or extension IDs that do
not match the official vendor extension.

## Rule 1: Known Sender Blocklist

### Rule Name

```text
High-Confidence Phishing - OKX Wallet Extension Impersonation
```

### Logic

```text
IF sender_address == "hpayMonitorPlatform@handpay.com.cn"
OR sender_domain == "handpay.com.cn"
OR sending_ip == "5.188.28.177"
OR sending_ip == "180.168.61.82"
OR url_contains == "inophbikolocpigmkhllfkdkiccjpggh"
THEN classify_as = "high_confidence_phishing"
AND action = "quarantine"
```

### Recommended Action

```text
Quarantine the message
Purge from recipient mailboxes
Block the sender and indicators
Notify the security team
```

## Rule 2: Crypto-Wallet Extension Lure

### Rule Name

```text
Suspicious Crypto-Wallet Extension Promotion
```

### Logic

```text
IF email_contains("OKX")
AND email_contains("Web3")
AND email_contains("wallet")
AND email_contains("Chrome Web Store")
AND sender_domain NOT IN ("okx.com", "web3.okx.com")
THEN classify_as = "suspicious"
AND action = "quarantine_for_review"
```

### Recommended Action

```text
Quarantine for analyst review
Compare embedded extension ID with the official vendor extension ID
Check SPF, DKIM, and DMARC results
```

## Rule 3: Emailed Extension ID Mismatch

### Rule Name

```text
Chrome Web Store Extension ID Does Not Match Official OKX Wallet
```

### Logic

```text
IF url_domain == "chromewebstore.google.com"
AND url_contains("inophbikolocpigmkhllfkdkiccjpggh")
AND url_does_not_contain("mcohilncbfahbmgdjkbpemcciiolgcge")
THEN classify_as = "suspicious"
AND action = "alert_and_quarantine"
```

### Recommended Action

```text
Alert the SOC
Quarantine the message
Search endpoint inventory for the extension ID
```

## Rule 4: DKIM Failure With Brand Mismatch

### Rule Name

```text
Failed DKIM With Brand-Domain Mismatch
```

### Logic

```text
IF dkim_result == "fail"
AND dmarc_result == "none"
AND sender_domain != claimed_brand_domain
THEN classify_as = "suspicious"
AND action = "increase_risk_score"
```

### Recommended Action

```text
Increase the message risk score
Route to quarantine for review
```

## Rule 5: Generic VPS Sender

### Rule Name

```text
Brand Email Sent From Generic VPS Hostname
```

### Logic

```text
IF sender_hostname_contains("fastvps-server.com")
OR sender_hostname_matches("ubuntu-s-*-vcpu-*")
THEN classify_as = "suspicious"
AND action = "increase_risk_score"
```

### Recommended Action

```text
Increase the message risk score
Review the sending infrastructure
```

## Splunk Search: Find Other Recipients

```spl
index=email_logs
(sender_address="hpayMonitorPlatform@handpay.com.cn"
OR sender_domain="handpay.com.cn"
OR sending_ip="5.188.28.177"
OR sending_ip="180.168.61.82"
OR url="*inophbikolocpigmkhllfkdkiccjpggh*"
OR subject="*OKX Web3 Extension*")
| stats count BY recipient, sender_address, sender_domain, sending_ip, url
| sort - count
```

Splunk’s `stats` command calculates aggregate statistics such as count, and the
`BY` clause groups results by the specified fields. [462][465][467]

## Splunk Search: Find Extension Installs

```spl
index=endpoint_logs
(browser_extension_id="inophbikolocpigmkhllfkdkiccjpggh"
OR event_type="browser_extension_installed")
| stats count BY host, user, browser_extension_id, event_type
| sort - count
```

## Sigma Rule: Suspicious OKX Extension Email

```yaml
title: Suspicious OKX Web3 Wallet Extension Email
id: 5b2f7c1e-8d4a-4f6b-9c3e-1a2b3c4d5e6f
status: experimental
description: Detects emails promoting an OKX Web3 wallet extension from a non-OKX sender domain
author: SOC Analyst Portfolio
date: 2026-12-12
logsource:
  product: email
  service: mail_gateway
detection:
  selection_brand:
    subject|contains:
      - 'OKX Web3 Extension'
      - 'OKX Wallet'
  selection_lure:
    body|contains:
      - 'Chrome Web Store'
      - 'Web3'
      - 'wallet'
  filter_official:
    sender_domain:
      - 'okx.com'
      - 'web3.okx.com'
  condition: selection_brand and selection_lure and not filter_official
falsepositives:
  - Legitimate OKX marketing sent through an authorized third-party mail provider
level: medium
tags:
  - attack.initial_access
  - attack.t1566
  - attack.t1566.002
```

Sigma rules are YAML documents containing detection logic that can be converted
into SIEM queries. [460][466][468]

## Microsoft 365 Mail Flow Rule Idea

Create a transport rule that:

- Matches the sender domain `handpay.com.cn`
- Matches the subject containing `OKX Web3 Extension`
- Matches messages containing the extension ID
  `inophbikolocpigmkhllfkdkiccjpggh`
- Applies the action **Quarantine**

Microsoft Defender for Office 365 supports quarantine policies that control what
recipients can do with quarantined messages. [470]

## Manual Triage Checklist

- Check SPF, DKIM, and DMARC results.
- Compare the sender domain with the claimed brand domain.
- Check whether the Return-Path matches the From address.
- Check whether the sending host is a generic VPS.
- Check whether the embedded URL uses the official vendor extension ID.
- Check whether the email uses urgency or trust claims.
- Search mail logs for other recipients.
- Search endpoint inventory for the extension ID.
- Block confirmed indicators at the email gateway, DNS filter, web proxy, and
  browser-extension policy.

## Detection Limitations

- Attackers can change domains, IP addresses, and extension IDs.
- A clean reputation result does not prove that an indicator is safe.
- Extension IDs can be reused or republished under different listings.
- Legitimate marketing emails may trigger broad brand-keyword rules.
- Some organizations do not log browser-extension installations.

## Conclusion

These rules provide layered detection across known indicators, brand
impersonation, authentication failures, extension-ID mismatches, and generic VPS
sending infrastructure.

The rules should be tested and tuned before deployment to reduce false
positives.
