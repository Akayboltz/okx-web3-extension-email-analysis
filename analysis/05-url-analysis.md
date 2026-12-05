# URL Analysis

## Purpose

This document analyzes the Chrome Web Store URL embedded in the suspicious OKX
Web3 extension email.

The URL was submitted to urlscan.io for safe analysis. No browser extension was
installed, and no wallet recovery phrase was entered.

## URL Analyzed

```text
https://chromewebstore.google.com/detail/окх-wаllеt-dashboard/inophbikolocpigmkhllfkdkiccjpggh?hl=fr&authuser=1
```

## URL Components

| Component | Value |
|---|---|
| Domain | chromewebstore.google.com |
| Extension title in URL | окх-wаllеt-dashboard (Cyrillic homoglyphs used in slug) |
| Extension ID | inophbikolocpigmkhllfkdkiccjpggh |
| Language parameter | hl=fr |
| Authentication user parameter | authuser=1 |

## Extension ID Comparison

| Source | Extension ID |
|---|---|
| URL embedded in the email | inophbikolocpigmkhllfkdkiccjpggh |
| Official OKX Wallet extension ID | mcohilncbfahbmgdjkbpemcciiolgcge |

The extension ID in the emailed URL does not match the official OKX Wallet
extension ID.

Chrome Web Store items are identified by a 32-character extension ID. [410][411]

## urlscan.io Results

| Field | Result |
|---|---|
| Scan date | December 5, 2026 (19:44:01 UTC) |
| Overall verdict | No classification |
| urlscan score | Not reported / Unclassified |
| Malicious verdict | None / No classification |
| Suspicious verdict | None / No classification |
| Phishing tag | None / No classification |
| Page IP address | 2607:f8b0:4004:c21::8a (IPv4 DNS A: 142.250.154.101) |
| Page ASN | AS15169 (GOOGLE - Google LLC, US) |
| Page country | United States (Scanned from US; Submitted from IN) |
| Server | Google Infrastructure (TLS cert issued by WE2) |
| Redirect chain | HTTP 301 redirect to `https://google.com` |
| HTTP requests | 42 requests (100% HTTPS, 100% IPv6, 1255 kB transfer, 3463 kB size) |
| Contacted domains | 5 domains, 11 subdomains, 10 IPs |
| Downloaded files | None reported in summary (4 cookies set) |
| Console warnings | Not captured in summary view |

urlscan.io result data includes page metadata, verdicts, network requests,
responses, and console logs. [406][409]

## Page Analysis

The urlscan.io scan showed that the submitted URL resolved to Google-owned infrastructure (`AS15169`, primary IP `2607:f8b0:4004:c21::8a` in the United States) and performed 42 HTTP transactions across 5 domains and 10 IPs.

Upon loading, the URL triggered an HTTP 301 redirect from the percent-encoded Cyrillic slug (`%D0%BE%D0%BA%D1%85-w%D0%B0ll%D0%B5t-dashboard`) to `/detail/empty-title/inophbikolocpigmkhllfkdkiccjpggh?hl=fr&authuser=1`. The resulting Chrome Web Store page rendered the French notice *"Cet élément n'est pas disponible"* ("This item is not available"), indicating the extension had already been removed or taken down from the store at the time of the scan. Because the page is hosted on Google's legitimate domain and no longer serves the extension payload, both urlscan.io and Google Safe Browsing returned a verdict of **No classification**.

## Extension Risk Assessment

The domain `chromewebstore.google.com` is a legitimate Google domain.

However, the email’s use of this domain does not make the email safe. The
important issue is that the email directs the user to an extension ID that
differs from the official OKX Wallet extension ID, and uses Cyrillic lookalike characters (homoglyphs) in the URL slug (`окх-wаllеt-dashboard`) to spoof the brand name.

Even though the extension was unavailable at the time of the scan, a recipient who clicked the link while it was active could have installed a fraudulent, copycat, or malicious wallet extension. This could expose wallet recovery phrases, private keys, or other sensitive information.

This is a potential risk, not a confirmed compromise. The extension was not
installed or analyzed in a sandbox during this investigation.

## Screenshot Evidence

Save the urlscan result page screenshot as:

```text
urlscan-chrome-web-store-url.png
```

## Initial Assessment

The URL itself points to the Chrome Web Store, which is a legitimate Google
domain.

However, the email should still be treated as suspicious because:

- The sender domain does not match OKX.
- The email failed DKIM validation.
- SPF and DMARC did not validate the sender.
- The emailed extension ID differs from the official OKX Wallet extension ID.
- The URL path uses Cyrillic homoglyphs (`окх-wаllеt`) to impersonate OKX.
- The email encourages the recipient to create or import a crypto wallet.
- The email contains JavaScript and Arabic-language comments.

## Conclusion

The URL should be treated as a malicious-extension distribution link
within a suspicious phishing email campaign (now inactive/removed from the Chrome Web Store).

The recommended action is to quarantine the email, block the sender and sending
infrastructure, and verify that no users previously installed extension ID `inophbikolocpigmkhllfkdkiccjpggh` in their browsers.
