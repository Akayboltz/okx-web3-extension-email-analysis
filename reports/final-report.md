# Final Investigation Report

## Incident Title

Suspicious OKX Web3 Wallet Extension Distribution Email

## Executive Summary

A suspicious email promoting an “OKX Web3 Extension” for Google Chrome was
analyzed from a SOC-analyst perspective.

The email claims to represent the OKX Web3 team and encourages the recipient to
install a crypto-wallet browser extension from the Chrome Web Store. It uses OKX
branding, trust claims, and a prominent installation button to persuade the
recipient to act.

The sender address uses the domain `handpay.com.cn`, which does not match OKX.
The message originated from a generic VPS hostname, and DKIM validation failed
because the signing key was not found.

The embedded Chrome Web Store link uses this extension ID:

```text
inophbikolocpigmkhllfkdkiccjpggh
```

The official OKX Wallet extension ID is:

```text
mcohilncbfahbmgdjkbpemcciiolgcge
```

The extension IDs do not match. At the time of analysis, the emailed extension
was no longer available in the Chrome Web Store.

Based on the available evidence, the email is assessed as a high-confidence
suspicious email and a potential malicious-extension distribution attempt.

## Incident Details

| Field | Value |
|---|---|
| Incident type | Suspicious crypto-wallet extension email |
| Impersonated or promoted brand | OKX Web3 Wallet |
| Sender address | hpayMonitorPlatform@handpay.com.cn |
| Sender domain | handpay.com.cn |
| Return-Path | hpayMonitorPlatform@handpay.com.cn |
| Initial sending IP | 5.188.28.177 |
| Outbound sending IP | 180.168.61.82 |
| Recipient | phishing@pot |
| Subject | родриго-f-p – 4.7/5 Rating: OKX Web3 Extension on Chrome Web Store |
| Date received | Wed, 08 Jul 2026 07:16:23 +0000 |
| Message-ID | 1783494983.a846f192f19a8fae@handpay.com.cn |
| Embedded URL | Chrome Web Store link with extension ID inophbikolocpigmkhllfkdkiccjpggh |
| Risk rating | High |

## Key Findings

### Sender and Brand Mismatch

The email promotes OKX, but the sender address uses:

```text
handpay.com.cn
```

OKX’s official domains include:

```text
okx.com
web3.okx.com
```

The sender domain does not match the promoted brand. This is a strong
brand-impersonation indicator.

### Email Authentication

| Control | Result | Assessment |
|---|---|---|
| SPF | none | The sender domain did not authorize the sending IP |
| DKIM | fail | The signing key was not found in DNS |
| DMARC | none | No DMARC validation result was produced |
| Sender ID | NONE | Sender ID did not produce a pass result |

The DKIM signing domain was:

```text
http://dev.roombird.ru/
```

This is incorrectly formatted as a URL rather than a valid email domain.

### Sending Infrastructure

The email originated from:

```text
sb8b3bcb5.fastvps-server.com
```

The initial sending IP address was:

```text
5.188.28.177
```

The message was sent from a root account:

```text
root@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06
```

A generic VPS hostname and root-account sender are unusual for a legitimate
brand’s email infrastructure.

### URL Analysis

The email contains a Chrome Web Store link with this extension ID:

```text
inophbikolocpigmkhllfkdkiccjpggh
```

The URL slug uses Cyrillic characters that resemble the Latin letters in “OKX
wallet dashboard.”

The link was submitted to urlscan.io. The scan resolved to Google-owned
infrastructure and returned no malicious classification. The page displayed:

```text
Cet élément n'est pas disponible
```

This indicates that the extension was not available at the time of analysis.

### Extension Analysis

| Source | Extension ID |
|---|---|
| Emailed link | inophbikolocpigmkhllfkdkiccjpggh |
| Official OKX Wallet | mcohilncbfahbmgdjkbpemcciiolgcge |

The extension IDs do not match.

A recipient who installed the emailed extension while it was available could have
installed a fraudulent, copycat, or malicious wallet extension.

### Threat Intelligence

| Indicator | VirusTotal Result |
|---|---|
| handpay.com.cn | 0/92 malicious detections |
| 5.188.28.177 | 0/92 malicious detections |
| 180.168.61.82 | 0/92 malicious detections |
| dev.roombird.ru | 0/92 malicious detections |

No malicious detections were observed at the time of analysis.

However, the absence of detections does not prove that the indicators are safe.
The sender domain, sending infrastructure, authentication results, and extension
ID mismatch remain suspicious.

### Social-Engineering Indicators

| Technique | Evidence |
|---|---|
| Brand impersonation | Email claims to represent OKX |
| Trust claims | “4.7/5 Rating,” “10 Million Users,” “Completely Secure” |
| Generic greeting | Addressed to “Web3 Enthusiasts and Blockchain Lovers” |
| Financial incentive | Promotion of a free crypto-wallet extension |
| Call to action | “Install from Chrome Web Store” |
| Lookalike characters | Cyrillic characters resemble “OKX wallet” |
| Crypto-wallet theme | Encourages wallet creation or import |

## Indicators of Compromise

| IOC Type | Value | Recommended Action |
|---|---|---|
| Sender address | hpayMonitorPlatform@handpay.com.cn | Block and investigate |
| Sender domain | handpay.com.cn | Investigate and monitor |
| Initial sending IP | 5.188.28.177 | Block or investigate |
| Outbound sending IP | 180.168.61.82 | Investigate |
| Initial sending host | sb8b3bcb5.fastvps-server.com | Investigate |
| DKIM domain | dev.roombird.ru | Investigate |
| Emailed extension ID | inophbikolocpigmkhllfkdkiccjpggh | Search endpoints and block |
| Official extension ID | mcohilncbfahbmgdjkbpemcciiolgcge | Use for verification |
| Message-ID | 1783494983.a846f192f19a8fae@handpay.com.cn | Search mail logs |
| Subject | родриго-f-p – 4.7/5 Rating: OKX Web3 Extension on Chrome Web Store | Search mail logs |

## MITRE ATT&CK Mapping

| Tactic | Technique | Technique ID | Evidence |
|---|---|---|---|
| Initial Access | Phishing | T1566 | Unsolicited email promoting a wallet extension |
| Initial Access | Spearphishing Link | T1566.002 | Embedded Chrome Web Store link |
| Execution | User Execution | T1204 | Recipient must install and use the extension |
| Execution | User Execution: Malicious Link | T1204.001 | Recipient must click the installation link |
| Credential Access | Credentials from Password Stores | T1555 | Potential risk if a fake wallet extension captures secrets |
| Collection | Data from Local System | T1005 | Potential risk if a malicious extension collects local data |

Techniques marked as potential were not observed during this investigation.

## Risk Assessment

| Category | Rating |
|---|---|
| Likelihood | High |
| Impact | High |
| Overall risk | High |

The likelihood is high because the email uses brand impersonation, a crypto-wallet
lure, failed DKIM validation, and a mismatched extension ID.

The impact is high because a malicious wallet extension could potentially access
wallet recovery phrases, private keys, or browser data.

## Recommended Response Actions

1. Quarantine similar emails.
2. Purge the message from affected mailboxes.
3. Block the sender address, sender domain, and sending IP addresses.
4. Block the emailed Chrome Web Store URL.
5. Search mail logs for the sender address, subject, Message-ID, and extension ID.
6. Search endpoint or browser-extension inventory for extension ID
   `inophbikolocpigmkhllfkdkiccjpggh`.
7. Determine whether any user installed the extension.
8. If installation is found, remove the extension and review browser activity.
9. Advise users not to enter wallet recovery phrases or private keys.
10. If a recovery phrase was entered, advise the user to move funds to a new
    wallet created on a trusted device.
11. Verify that users who need OKX Wallet use the official extension ID
    `mcohilncbfahbmgdjkbpemcciiolgcge`.
12. Provide phishing-awareness guidance on crypto-wallet scams.

## Evidence Limitations

The extension was not installed or executed during this investigation.

The extension payload was not analyzed in a sandbox. Therefore, it was not
possible to confirm whether the extension was malicious, what permissions it
requested, or whether it attempted to access wallet secrets.

The Chrome Web Store page was unavailable at the time of analysis, so the
extension listing could not be reviewed in full.

VirusTotal returned no malicious detections for the sender domain and IP
addresses, but this does not prove that the indicators are safe.

## Conclusion

The email should be classified as a high-confidence suspicious email and a
potential malicious-extension distribution attempt.

The email uses OKX branding, crypto-wallet incentives, trust claims, a mismatched
sender domain, failed DKIM validation, suspicious sending infrastructure, and an
extension ID that differs from the official OKX Wallet extension.

The recommended response is to quarantine the email, block the identified
indicators, determine whether any user installed the extension, and assess whether
any wallet recovery phrase or private key was exposed.
