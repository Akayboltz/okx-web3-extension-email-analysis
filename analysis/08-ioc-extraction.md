# IOC Extraction

## Purpose

This document lists the indicators of compromise (IOCs) identified in the
suspicious OKX Web3 extension email.

The indicators are grouped by type and include recommended response actions.

An indicator of compromise is a clue or observable artifact that suggests an
incident may have occurred or may be occurring. [436][439]

## IOC Summary

| IOC Type | Value | Confidence | Recommended Action |
|---|---|---|---|
| Sender address | hpayMonitorPlatform@handpay.com.cn | High | Block and investigate |
| Sender domain | handpay.com.cn | High | Investigate and monitor |
| Initial sending IP | 5.188.28.177 | High | Block or investigate |
| Outbound sending IP | 180.168.61.82 | Medium | Investigate |
| Initial sending host | sb8b3bcb5.fastvps-server.com | Medium | Investigate |
| Internal mail server | HPEX15.handpay.com.cn | Low | Context only |
| DKIM signing domain | http://dev.roombird.ru/ | High | Investigate |
| Parent DKIM domain | roombird.ru | Medium | Investigate |
| Emailed extension ID | inophbikolocpigmkhllfkdkiccjpggh | High | Search endpoints and block |
| Official extension ID | mcohilncbfahbmgdjkbpemcciiolgcge | Informational | Use for verification |
| Emailed URL | https://chromewebstore.google.com/detail/окх-wаllеt-dashboard/inophbikolocpigmkhllfkdkiccjpggh?hl=fr&authuser=1 | High | Block and investigate |
| Message-ID | 1783494983.a846f192f19a8fae@handpay.com.cn | Medium | Search mail logs |
| Subject | родриго-f-p – 4.7/5 Rating: OKX Web3 Extension on Chrome Web Store | Medium | Search mail logs |
| Return-Path | hpayMonitorPlatform@handpay.com.cn | Medium | Search mail logs |

## Network Indicators

### IP Addresses

| IP Address | Role | Notes |
|---|---|---|
| 5.188.28.177 | Initial sending IP | Associated with AS200487, OOO VPS, Russia |
| 180.168.61.82 | Outbound sending IP | Associated with AS4812, China Telecom Group, China |

### Domains

| Domain | Role | Notes |
|---|---|---|
| handpay.com.cn | Sender domain | Does not match OKX |
| dev.roombird.ru | DKIM signing domain | Incorrectly formatted as a URL in the header |
| roombird.ru | Parent domain | Parent of dev.roombird.ru |

### Hostnames

| Hostname | Role | Notes |
|---|---|---|
| sb8b3bcb5.fastvps-server.com | Initial sending host | Generic VPS-style hostname |
| HPEX15.handpay.com.cn | Internal mail server | Relay infrastructure |
| spam1.handpay.com.cn | Outbound mail server | Outbound relay |

## Email Indicators

| Field | Value |
|---|---|
| From | OKX Extension <hpayMonitorPlatform@handpay.com.cn> |
| Return-Path | hpayMonitorPlatform@handpay.com.cn |
| To | phishing@pot |
| Subject | родриго-f-p – 4.7/5 Rating: OKX Web3 Extension on Chrome Web Store |
| Message-ID | 1783494983.a846f192f19a8fae@handpay.com.cn |
| Date | Wed, 08 Jul 2026 07:16:23 +0000 |

## URL Indicators

### Emailed URL

```text
[https://chromewebstore.google.com/detail/окх-wаllеt-dashboard/inophbikolocpigmkhllfkdkiccjpggh?hl=fr&authuser=1](https://chromewebstore.google.com/detail/окх-wаllеt-dashboard/inophbikolocpigmkhllfkdkiccjpggh?hl=fr&authuser=1)
```

### URL Components

| Component | Value |
|---|---|
| Domain | chromewebstore.google.com |
| Extension ID | inophbikolocpigmkhllfkdkiccjpggh |
| Slug | окх-wаllеt-dashboard |
| Language parameter | hl=fr |
| Auth user parameter | authuser=1 |

## Browser-Extension Indicators

| Indicator | Value |
|---|---|
| Emailed extension ID | inophbikolocpigmkhllfkdkiccjpggh |
| Official OKX Wallet extension ID | mcohilncbfahbmgdjkbpemcciiolgcge |
| Emailed extension status | Not available at time of analysis |

The emailed extension ID does not match the official OKX Wallet extension ID.

## Authentication Indicators

| Control | Result |
|---|---|
| SPF | none |
| DKIM | fail |
| DMARC | none |
| Sender ID | NONE |

## Recommended Actions

1. Block the sender address `hpayMonitorPlatform@handpay.com.cn`.
2. Block or monitor the sender domain `handpay.com.cn`.
3. Block or investigate the initial sending IP `5.188.28.177`.
4. Investigate the outbound sending IP `180.168.61.82`.
5. Search mail logs for the sender address, Return-Path, Message-ID, and subject.
6. Block the emailed Chrome Web Store URL at the email gateway and web proxy.
7. Search endpoint-management or browser-extension inventory for extension ID `inophbikolocpigmkhllfkdkiccjpggh`.
8. Determine whether any user installed the emailed extension.
9. If installation is found, remove the extension and review browser activity.
10. Advise users not to enter wallet recovery phrases or private keys.
11. Verify that users who need OKX Wallet use the official extension ID `mcohilncbfahbmgdjkbpemcciiolgcge`.

## IOC Confidence Levels

| Confidence | Meaning |
|---|---|
| High | Directly observed in the email and strongly associated with the suspicious activity |
| Medium | Observed in the email but may be shared or legitimate infrastructure |
| Low | Contextual or supporting information only |
| Informational | Used for verification, not for blocking |

## Important Note

A clean VirusTotal result does not prove that an indicator is safe. Newly
registered domains, compromised servers, and unreported infrastructure may not
yet have malicious detections.

The IOCs in this document should be used alongside the header analysis, URL
analysis, extension analysis, and phishing-indicator assessment.

## Conclusion

The email contains multiple high-confidence IOCs across sender identity, sending
infrastructure, email authentication, URL construction, and browser-extension
distribution.

These indicators can support blocking, mail-log hunting, endpoint searches, and
user-impact assessment.
