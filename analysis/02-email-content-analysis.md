# Email Content Analysis

## Purpose

This document records the analysis of the Base64-encoded email content.

The email contains both a plain-text version and an HTML version. Both versions
promote an “OKX Web3 Extension” and encourage the recipient to install it from
the Chrome Web Store.

## Decoding Method

The Base64-encoded content was decoded using CyberChef’s `From Base64`
operation.

CyberChef’s `From Base64` operation converts Base64-encoded data back into its
original readable format. [338][339]

## Plain-Text Content

The plain-text body promotes an OKX Web3 Extension and describes it as a gateway
to Web3 in the Chrome browser.

The email claims that the extension provides:

- An integrated Web3 wallet
- Direct access to decentralized applications
- A built-in decentralized exchange
- Multi-network support
- Advanced security
- A full English interface

## HTML Content

The HTML body contains a styled promotional email with:

- A header identifying the message as “OKX Web3 Extension”
- A recipient section addressed to “Web3 Enthusiasts and Blockchain Lovers”
- A subject line promoting the extension
- Claims about security, user count, ratings, and blockchain support
- An installation button labeled “Install from Chrome Web Store”
- A footer claiming OKX contact details

## Installation Link

The visible installation button links to:

```text
[https://chromewebstore.google.com/detail/окх-wаllеt-dashboard/inophbikolocpigmkhllfkdkiccjpggh?hl=fr&authuser=1](https://chromewebstore.google.com/detail/окх-wаllеt-dashboard/inophbikolocpigmkhllfkdkiccjpggh?hl=fr&authuser=1)
```

The extension ID in this URL is:

```text
inophbikolocpigmkhllfkdkiccjpggh
```

## Extension ID Mismatch

| Source | Extension ID |
|---|---|
| Visible installation link | inophbikolocpigmkhllfkdkiccjpggh |
| JavaScript inside the HTML | mcohilncbfahbmgdjkbpemcciiolgcge |
| Official OKX Wallet extension ID | mcohilncbfahbmgdjkbpemcciiolgcge |

The visible installation link uses an extension ID that does not match the
official OKX Wallet extension ID.

The JavaScript embedded in the HTML refers to the official OKX Wallet extension
ID, but the visible button directs the user to a different Chrome Web Store
listing.

## URL Extraction

The following URLs were identified in the decoded email content:

```text
[https://chromewebstore.google.com/detail/окх-wаllеt-dashboard/inophbikolocpigmkhllfkdkiccjpggh?hl=fr&authuser=1](https://chromewebstore.google.com/detail/окх-wаllеt-dashboard/inophbikolocpigmkhllfkdkiccjpggh?hl=fr&authuser=1)
[https://chromewebstore.google.com/detail/okx-web3-wallet/mcohilncbfahbmgdjkbpemcciiolgcge](https://chromewebstore.google.com/detail/okx-web3-wallet/mcohilncbfahbmgdjkbpemcciiolgcge)
[https://okx.com/](https://okx.com/)
[https://t.me/OKX](https://t.me/OKX)
```

## Suspicious Content

- The sender domain does not match OKX.
- The email promotes a crypto wallet extension.
- The email encourages the recipient to create or import a wallet.
- The visible extension ID differs from the official OKX extension ID.
- The email contains JavaScript and Arabic-language comments.
- The email makes strong security and trust claims without verifiable evidence.

## Initial Assessment

The email is a high-confidence suspicious crypto-wallet extension promotion.

It should be investigated as a potential malicious-extension distribution or
crypto-wallet phishing campaign. The final assessment should consider the sender
infrastructure, email authentication results, URL analysis, and extension
verification.
