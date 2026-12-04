# Email Header Analysis

## Purpose

This document analyzes the email headers of a suspicious email promoting an
“OKX Web3 Extension.”

The analysis focuses on the sender identity, delivery path, sending
infrastructure, and email-authentication results shown by Google Admin Toolbox
Messageheader.

## Email Metadata

| Field | Value |
|---|---|
| From | OKX Extension <hpayMonitorPlatform@handpay.com.cn> |
| To | phishing@pot |
| Subject | родриго-f-p – 4.7/5 Rating: OKX Web3 Extension on Chrome Web Store |
| Date | Wed, 08 Jul 2026 07:16:23 +0000 |
| Message-ID | 1783494983.a846f192f19a8fae@handpay.com.cn |
| Return-Path | hpayMonitorPlatform@handpay.com.cn |
| Recipient | phishing@pot |

## Sender Analysis

The email claims to promote an OKX Web3 extension, but the sender address uses
the domain:

```text
handpay.com.cn
```

This domain does not match OKX’s official domains, such as:

```text
okx.com
web3.okx.com
```

The sender display name is “OKX Extension,” but the actual sender domain is
unrelated to OKX. This is a strong brand-impersonation or misleading-sender
indicator.

## Delivery Path

The message followed this general path:

```text
sb8b3bcb5.fastvps-server.com
→ HPEX15.handpay.com.cn
→ spam1.handpay.com.cn
→ Microsoft 365 / Outlook protection infrastructure
→ phishing@pot
```

The initial sending host was:

```text
sb8b3bcb5.fastvps-server.com
```

The initial sending IP address was:

```text
5.188.28.177
```

The message was then received by `HPEX15.handpay.com.cn` and relayed through
`spam1.handpay.com.cn` using IP address `180.168.61.82`.

## Sending Infrastructure

| Field | Value |
|---|---|
| Initial sending host | sb8b3bcb5.fastvps-server.com |
| Initial sending IP | 5.188.28.177 |
| Internal mail server | HPEX15.handpay.com.cn |
| Internal mail-server IP | 10.148.192.86 |
| Outbound mail server | spam1.handpay.com.cn |
| Outbound sending IP | 180.168.61.82 |

The hostname `sb8b3bcb5.fastvps-server.com` appears to be a generic
virtual-private-server hostname rather than an official OKX email infrastructure
hostname.

The email was sent from the root account:

```text
root@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06
```

This is unusual for a legitimate business email environment.

## Email Authentication Results

| Authentication Control | Result | Assessment |
|---|---|---|
| SPF | none | The sender domain did not designate the sending IP as authorized |
| DKIM | fail | The DKIM signature could not be validated because the signing key was not found |
| DMARC | none | No DMARC validation result was produced |
| Sender ID | NONE | Sender ID did not produce a pass result |

The raw authentication header states:

```text
spf=none (sender IP is 180.168.61.82)
smtp.mailfrom=handpay.com.cn;
dkim=fail (no key for signature)
header.d=http://dev.roombird.ru/;
dmarc=none action=none
header.from=handpay.com.cn;
```

## DKIM Analysis

The DKIM signature uses this domain:

```text
http://dev.roombird.ru/
```

This is not a valid email domain. A valid DKIM signing domain should be a domain
name, such as `example.com`, rather than a URL beginning with `http://`.

The DKIM result was:

```text
dkim=fail (no key for signature)
```

This means the public key required to validate the DKIM signature could not be
found in DNS.

## SPF Analysis

SPF returned:

```text
none
```

The header states:

```text
handpay.com.cn does not designate permitted sender hosts
```

This means that `handpay.com.cn` did not publish an SPF record that authorized
the sending IP address `180.168.61.82`.

## DMARC Analysis

DMARC returned:

```text
none
```

This means that DMARC did not produce a pass or fail result for the message.

DMARC evaluates SPF and DKIM results and checks whether the authenticated
domain aligns with the visible `From` domain. [383][384]

## Key Findings

- The sender domain does not match the promoted brand.
- The initial sending host appears to be a generic VPS.
- The message originated from a root account on an Ubuntu cloud server.
- SPF did not authorize the sending IP.
- DKIM validation failed because the signing key was not found.
- DMARC did not validate the message.
- The DKIM signing domain was incorrectly formatted as a URL.
- Sender ID did not produce a pass result.

## Initial Assessment

The email should be treated as a high-confidence suspicious email.

The sender infrastructure and authentication results do not support the claim
that the message was sent by OKX. The email should be investigated as a
potential crypto-wallet phishing or malicious-extension distribution campaign.
