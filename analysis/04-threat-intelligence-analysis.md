# Threat Intelligence Analysis

## Purpose

This document records the VirusTotal enrichment results for the sender domain,
sending IP addresses, and DKIM-related domain identified in the suspicious OKX
Web3 extension email.

The results below are based on the information available in VirusTotal at the
time of analysis.

## Indicators Analyzed

| Indicator Type | Value |
|---|---|
| Sender domain | handpay.com.cn |
| Initial sending IP | 5.188.28.177 |
| Outbound sending IP | 180.168.61.82 |
| DKIM-related domain | dev.roombird.ru |

## Sender Domain Analysis

### handpay.com.cn

| Field | Result |
|---|---|
| VirusTotal detection ratio | 0 / 92 |
| Community score | 0 (Neutral / Unscored) |
| First seen | Not shown in Detection view |
| Last seen | 17 days ago (per VirusTotal Last Analysis Date) |
| Registrar | Not shown in Detection view |
| DNS resolutions | Not shown in Detection view |
| Related URLs | Not shown in Detection view |
| Related files | At least 10 detected files communicating with this domain |
| Related domains | Not shown in Detection view |
| VirusTotal verdict | Clean (0 malicious detections; tagged `top-1M`) |

### Analysis

No malicious detections were observed in VirusTotal at the time of analysis.
The visible security-vendor results were clean or unrated, and the domain carried
a `top-1M` tag.

VirusTotal also associated the domain with communicating files observed during
sandboxed execution. This relationship indicates that files have communicated
with the domain, but it does not by itself prove that the domain or the files are
malicious.

The sender-domain mismatch, failed DKIM validation, and unrelated sending
infrastructure remain the primary suspicious indicators in this email.

## Sending IP Analysis

### 5.188.28.177

| Field | Result |
|---|---|
| VirusTotal detection ratio | 0 / 92 |
| Community score | 0 (Neutral / Unscored) |
| First seen | Not shown in Detection view |
| Last seen | 16 hours ago (per VirusTotal Last Analysis Date) |
| ASN | AS 200487 (OOO VPS) — Subnet `5.188.24.0/21` |
| Country | RU (Russia) |
| Related URLs | Not shown in Detection view |
| Related domains | Not shown in Detection view |
| Related files | Not shown in Detection view |
| VirusTotal verdict | Clean (0 malicious detections; tagged `self-signed`) |

### Analysis

No malicious detections were observed in VirusTotal at the time of analysis.
The visible security-vendor results were clean or unrated.

The IP address belongs to AS200487, associated with OOO VPS, and is located in
Russia. VirusTotal assigned the IP address a `self-signed` tag.

The `self-signed` tag may indicate the presence of a self-signed certificate, but
it does not by itself prove that the IP address is malicious. The IP address is
still suspicious in this investigation because it was the initial sending
infrastructure for an email impersonating or promoting OKX.

### 180.168.61.82

| Field | Result |
|---|---|
| VirusTotal detection ratio | 0 / 92 |
| Community score | 0 (Neutral / Unscored) |
| First seen | Not shown in Detection view |
| Last seen | 18 days ago (per VirusTotal Last Analysis Date) |
| ASN | AS 4812 (China Telecom (Group)) — Subnet `180.168.0.0/13` |
| Country | CN (China) |
| Related URLs | Not shown in Detection view |
| Related domains | Not shown in Detection view |
| Related files | Not shown in Detection view |
| VirusTotal verdict | Clean / Unrated (0 malicious detections; visible vendors Unrated) |

### Analysis

No malicious detections were observed in VirusTotal at the time of analysis.
The visible security-vendor results were unrated.

The IP address is associated with AS4812, China Telecom Group, and is located in
China. The absence of vendor categorization should be treated as limited
reputation data rather than proof that the IP address is safe.

The IP address remains relevant because it was the outbound sending IP address
for the suspicious email.


## DKIM-Related Domain Analysis

### dev.roombird.ru

| Field | Result |
|---|---|
| VirusTotal detection ratio | 0 / 92 |
| Community score | 0 (Neutral / Unscored) |
| First seen | Not shown in Detection view |
| Last seen | 11 days ago (per VirusTotal Last Analysis Date) |
| Registrar | REGRU-RU |
| DNS resolutions | Not shown in Detection view |
| Related URLs | Not shown in Detection view |
| Related files | Not shown in Detection view |
| Related domains | Parent domain: `roombird.ru` |
| VirusTotal verdict | Clean (0 malicious detections; tagged `ads`, `business and economy`, `self-signed`) |

### Analysis

No malicious detections were observed in VirusTotal at the time of analysis.
The visible security-vendor results were clean or unrated.

The domain is a subdomain of `roombird.ru` and was registered through REGRU-RU.
VirusTotal associated it with the tags `ads`, `business and economy`, and
`self-signed`.

The domain is relevant because it appeared in the DKIM header as the signing
domain. However, the DKIM header used the value `http://dev.roombird.ru/`, which
is incorrectly formatted as a URL rather than a valid email domain.

## Important Assessment Note

A clean VirusTotal result does **not** prove that an indicator is safe.

Threat actors can use newly registered domains, compromised servers, or
infrastructure that has not yet been widely reported. The absence of detections
should be recorded as:

```text
No malicious detections were observed in VirusTotal at the time of analysis.
```

Do not write:

```text
The indicator is safe.
```

## Initial Threat Intelligence Assessment

Based on the VirusTotal results:

- The sender domain `handpay.com.cn` had no malicious VirusTotal detections at the time of analysis (0/92), although VirusTotal associated it with communicating files.
- The IP address `5.188.28.177` had no malicious VirusTotal detections at the time of analysis (0/92).
- The IP address `180.168.61.82` had no malicious VirusTotal detections at the time of analysis (0/92); visible vendor results were unrated.
- The domain `dev.roombird.ru` had no malicious VirusTotal detections at the time of analysis (0/92).

## Conclusion

The VirusTotal results did not identify malicious detections for the sender
domain, sending IP addresses, or DKIM-related domain at the time of analysis.

However, the absence of detections does not establish that the indicators are
safe. The email still contains multiple high-confidence suspicious indicators:

- The sender domain does not match the promoted OKX brand.
- The email was sent from a generic VPS hostname and root account.
- SPF did not authorize the sending IP address.
- DKIM validation failed because the signing key was not found.
- DMARC did not validate the message.
- The DKIM signing domain was incorrectly formatted as a URL.
- The embedded Chrome Web Store link uses an extension ID different from the
  official OKX Wallet extension ID.

Therefore, the email should be quarantined and investigated as a potential
crypto-wallet phishing or malicious-extension distribution campaign.
