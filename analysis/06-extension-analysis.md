# Extension Analysis

## Purpose

This document compares the Chrome Web Store extension promoted in the suspicious
OKX Web3 extension email with the official OKX Wallet extension.

No extension was installed, and no wallet recovery phrase was entered during this
analysis.

## Extension ID Comparison

| Source | Extension ID |
|---|---|
| Extension promoted in the email | inophbikolocpigmkhllfkdkiccjpggh |
| Official OKX Wallet extension | mcohilncbfahbmgdjkbpemcciiolgcge |

The extension ID promoted in the email does not match the official OKX Wallet
extension ID.

Chrome Web Store items are identified by a 32-character extension ID. [410][411]

## Emailed Extension Analysis

The emailed link points to the following Chrome Web Store extension:

```text
inophbikolocpigmkhllfkdkiccjpggh
```

At the time of analysis, the Chrome Web Store page displayed the following
message:

```text
Cet élément n'est pas disponible
```

This means that the item was not available at the time of analysis.

The item may have been removed, unpublished, restricted, or otherwise made
unavailable. The exact reason for its unavailability cannot be determined from
the available evidence.

## URL Slug Analysis

The emailed URL contains the following extension title:

```text
окх-wаllеt-dashboard
```

This title uses Cyrillic characters that resemble the Latin letters in “OKX
wallet dashboard.”

This is a brand-impersonation indicator. However, the use of lookalike characters
does not by itself prove that the extension was malicious.

## Official OKX Extension Analysis

The official OKX Wallet extension uses the following extension ID:

```text
mcohilncbfahbmgdjkbpemcciiolgcge
```

The official extension is listed as:

```text
OKX Wallet
```

The official extension ID should be used when verifying whether a user installed
the legitimate OKX Wallet extension.

## Risk Assessment

The emailed extension ID differs from the official OKX Wallet extension ID.

This creates a risk that a recipient could install a fraudulent, copycat, or
malicious wallet extension instead of the official OKX Wallet extension.

If a malicious extension were installed, it could potentially request access to
wallet recovery phrases, private keys, or other sensitive information.

This is a potential risk, not a confirmed compromise. The extension was not
installed or analyzed in a sandbox during this investigation.

Chrome Web Store policy prohibits products from pretending to be another company
or representing that they are authorized or produced by another organization when
that is not the case. [417][418]

## Initial Assessment

The email should be treated as a potential malicious-extension distribution
attempt.

The main concern is not that the Chrome Web Store domain is malicious, but that
the email directs users to an extension ID that differs from the official OKX
Wallet extension ID.

## Recommended Actions

1. Quarantine similar emails.
2. Block the sender address and sending infrastructure.
3. Search endpoint logs for installations of extension ID `inophbikolocpigmkhllfkdkiccjpggh`.
4. Determine whether any user installed the extension.
5. If installation is identified, remove the extension and review browser extensions.
6. Advise users not to enter wallet recovery phrases or private keys.
7. Verify that users who need OKX Wallet use the official extension ID.

## Conclusion

The emailed Chrome Web Store extension ID does not match the official OKX Wallet
extension ID.

The extension was unavailable at the time of analysis, but the email still
contains multiple suspicious indicators, including sender-domain mismatch, failed
email authentication, brand impersonation, and a mismatched extension ID.

The email should be investigated as a potential crypto-wallet phishing or
malicious-extension distribution campaign.
