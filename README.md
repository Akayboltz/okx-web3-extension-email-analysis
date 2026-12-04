# OKX Web3 Wallet Suspicious Extension Email Analysis

## Project Overview

This project analyzes a suspicious email promoting an “OKX Web3 Extension” for
Google Chrome.

The email claims to offer a crypto wallet extension and directs the recipient to
a Chrome Web Store link. However, the sender domain, sending infrastructure, and
email authentication results do not support the claim that the message originated
from OKX.

The embedded Chrome Web Store link also uses an extension ID that differs from
the official OKX Wallet extension ID.

## Objective

Perform a SOC-style phishing-email investigation and determine whether the email
should be treated as a suspicious or potentially malicious crypto-wallet
extension distribution attempt.

## Skills Demonstrated

- Email-header analysis
- SPF, DKIM, and DMARC analysis
- Sender-domain analysis
- Sending-infrastructure analysis
- IOC extraction
- URL analysis
- Browser-extension risk assessment
- Threat-intelligence enrichment
- MITRE ATT&CK mapping
- Incident-response planning
- Detection-rule creation

## Tools Used

- Google Admin Toolbox Messageheader
- urlscan.io
- VirusTotal
- CyberChef or another Base64 decoder
- GitHub

## Disclaimer

This project is for educational and defensive-security purposes only.

No browser extension was installed, no wallet recovery phrase was entered, and no
malicious file was executed. The analysis is based on the raw email headers,
Base64-encoded email content, URL indicators, and publicly available
threat-intelligence information.

## Project Structure

```text
sample-email/       Raw email and readable email content
analysis/           Technical analysis documents
response/           Incident-response and detection guidance
screenshots/        Evidence screenshots
reports/            Final investigation report
```

## Author

Created by [Your Name] as part of a SOC-analyst portfolio project.
