# Phishing Indicators

## Purpose

This document identifies the phishing and social-engineering indicators present
in the suspicious OKX Web3 extension email.

Each indicator is mapped to the evidence observed during the investigation.

## Summary of Indicators

| Indicator | Observed | Severity |
|---|---|---|
| Sender-domain mismatch | Yes | High |
| Brand impersonation | Yes | High |
| Failed DKIM validation | Yes | High |
| SPF did not authorize the sender | Yes | High |
| DMARC did not validate the message | Yes | High |
| Suspicious sending infrastructure | Yes | High |
| Extension-ID mismatch | Yes | High |
| Lookalike characters in URL | Yes | Medium |
| Generic greeting | Yes | Low |
| Urgency and trust claims | Yes | Medium |
| Crypto-wallet theme | Yes | Medium |
| Hidden JavaScript in email | Yes | Medium |

## 1. Sender-Domain Mismatch

The email claims to promote OKX, but the sender address uses the domain:

```text
handpay.com.cn
```

OKX’s official domains include:

```text
okx.com
web3.okx.com
```

A legitimate brand email should normally originate from a domain controlled by
the brand. The sender domain does not match the promoted brand.

CISA identifies suspicious sender addresses that imitate a legitimate business
as a common phishing indicator. [225][226]

## 2. Brand Impersonation

The sender display name is:

```text
OKX Extension
```

The email body uses OKX branding, claims to represent the “OKX Web3 Team,” and
lists OKX contact details.

However, the message did not originate from an OKX-controlled domain.

This is a brand-impersonation indicator.

## 3. Failed DKIM Validation

The DKIM result was:

```text
dkim=fail (no key for signature)
```

The DKIM signing domain was:

```text
http://dev.roombird.ru/
```

This value is incorrectly formatted as a URL rather than a valid domain name.

DKIM validation failed because the public key required to verify the signature
could not be found in DNS.

## 4. SPF Did Not Authorize the Sender

The SPF result was:

```text
spf=none
```

The header states:

```text
handpay.com.cn does not designate permitted sender hosts
```

This means the domain did not publish an SPF record authorizing the sending IP
address.

SPF helps detect sender spoofing, and a `none` result means no SPF policy was
available for the sending domain. [224][429]

## 5. DMARC Did Not Validate the Message

The DMARC result was:

```text
dmarc=none
```

No DMARC pass or fail result was produced for the message.

DMARC checks whether SPF or DKIM aligns with the visible `From` domain. A `none`
result means DMARC did not validate the message.

## 6. Suspicious Sending Infrastructure

The email originated from:

```text
sb8b3bcb5.fastvps-server.com
```

The initial sending IP address was:

```text
5.188.28.177
```

The message was sent from the root account:

```text
root@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06
```

A generic VPS hostname and root-account sender are unusual for a legitimate
brand’s email infrastructure.

## 7. Extension-ID Mismatch

The emailed Chrome Web Store link uses this extension ID:

```text
inophbikolocpigmkhllfkdkiccjpggh
```

The official OKX Wallet extension ID is:

```text
mcohilncbfahbmgdjkbpemcciiolgcge
```

The extension IDs do not match.

This is a high-severity indicator because a user could install a fraudulent or
copycat wallet extension instead of the official one.

## 8. Lookalike Characters in the URL

The URL slug is:

```text
окх-wаllеt-dashboard
```

This uses Cyrillic characters that resemble the Latin letters in “OKX wallet
dashboard.”

Lookalike characters can be used to make a malicious URL appear legitimate.

CISA notes that spoofed links may use variations in spelling or a different
domain to imitate a legitimate site. [225][226]

## 9. Generic Greeting

The email is addressed to:

```text
Web3 Enthusiasts and Blockchain Lovers
```

It does not use the recipient’s name or a specific account reference.

A generic greeting is a common phishing indicator because attackers often do not
know the recipient’s identity. [430][432]

## 10. Urgency and Trust Claims

The email uses several persuasive claims:

- “Free Available”
- “4.7/5 Rating”
- “10 Million Users Worldwide”
- “Completely Secure”
- “24/7 technical support”

These claims create a sense of legitimacy and encourage the recipient to install
the extension.

CISA warns that phishing messages often use urgency or emotionally appealing
language to persuade users to act quickly. [46][226]

## 11. Crypto-Wallet Theme

The email encourages the recipient to:

- Install a Web3 wallet extension
- Create a new wallet
- Import an existing wallet
- Interact with decentralized applications
- Exchange cryptocurrency

Crypto-wallet-themed phishing is high risk because wallet recovery phrases and
private keys can provide direct access to funds.

## 12. Hidden JavaScript in the Email

The HTML body contains JavaScript and Arabic-language comments.

The script includes a console message referencing a Chrome Web Store URL, while
the visible button links to a different extension ID.

Embedded scripts in email are unusual and should be treated as suspicious.

## Indicator Severity Summary

### High-Severity Indicators

- Sender-domain mismatch
- Brand impersonation
- Failed DKIM validation
- SPF did not authorize the sender
- DMARC did not validate the message
- Suspicious sending infrastructure
- Extension-ID mismatch

### Medium-Severity Indicators

- Lookalike characters in the URL
- Urgency and trust claims
- Crypto-wallet theme
- Hidden JavaScript in the email

### Low-Severity Indicators

- Generic greeting

## Conclusion

The email contains multiple independent phishing indicators across sender
identity, email authentication, infrastructure, URL construction, and
social-engineering content.

The combination of these indicators supports a high-confidence suspicious-email
assessment and justifies quarantine and further investigation.
