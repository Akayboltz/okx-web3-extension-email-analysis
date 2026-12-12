# MITRE ATT&CK Mapping

## Purpose

This document maps the observed behavior in the suspicious OKX Web3 extension
email to MITRE ATT&CK Enterprise techniques.

The mapping distinguishes between behavior that was directly observed and
potential impact that was not confirmed.

## Mapping Summary

| Tactic | Technique | Technique ID | Evidence | Status |
|---|---|---|---|---|
| Initial Access | Phishing | T1566 | Unsolicited email promoting an OKX wallet extension | Observed |
| Initial Access | Spearphishing Link | T1566.002 | Email contains a Chrome Web Store installation link | Observed |
| Execution | User Execution | T1204 | Recipient must click the link and install the extension | Observed |
| Execution | User Execution: Malicious Link | T1204.001 | Email encourages the recipient to install the extension from an external link | Observed |
| Credential Access | Credentials from Password Stores | T1555 | Potential risk if a fake wallet extension captures recovery phrases or credentials | Potential |
| Credential Access | Credentials from Web Browsers | T1555.003 | Potential risk if a malicious extension reads browser-stored credentials | Potential |
| Collection | Data from Local System | T1005 | Potential risk if a malicious extension collects local wallet data | Potential |

## T1566 — Phishing

### Tactic

Initial Access

### Description

Adversaries may send phishing messages to gain access to victim systems. Phishing
can be targeted or untargeted and may use social-engineering techniques to
persuade a user to act. [178]

### Evidence

The email is unsolicited and promotes an “OKX Web3 Extension.”

It uses:

- OKX branding
- A generic greeting
- Trust claims such as “Completely Secure”
- A Chrome Web Store installation link

### Assessment

Observed. The email is a phishing-style message that attempts to persuade the
recipient to install a browser extension.

## T1566.002 — Spearphishing Link

### Tactic

Initial Access

### Description

Adversaries may send spearphishing emails containing a malicious link to gain
access to victim systems. [177]

### Evidence

The email contains a link to:

```text
[https://chromewebstore.google.com/detail/окх-wаllеt-dashboard/inophbikolocpigmkhllfkdkiccjpggh?hl=fr&authuser=1](https://chromewebstore.google.com/detail/окх-wаllеt-dashboard/inophbikolocpigmkhllfkdkiccjpggh?hl=fr&authuser=1)
```

The link uses an extension ID that differs from the official OKX Wallet
extension ID.

### Assessment

Observed. The email relies on a link to deliver the user to a Chrome Web Store
extension listing.

## T1204 — User Execution

### Tactic

Execution

### Description

Adversaries may rely on a user to execute malicious code. This often requires
social engineering to persuade the user to open a file or click a link. [234]

### Evidence

The email instructs the recipient to:

1. Install the extension from the Chrome Web Store.
2. Create a new wallet or import an existing wallet.
3. Interact with decentralized applications.
4. Exchange cryptocurrency.

### Assessment

Observed. The attack depends on the recipient installing and using the
extension.

## T1204.001 — User Execution: Malicious Link

### Tactic

Execution

### Description

Adversaries may rely on a user clicking a malicious link to gain execution. This
is typically follow-on behavior from spearphishing links. [443]

### Evidence

The email contains a prominent button labeled:

```text
Install from Chrome Web Store
```

The button links to an extension ID that differs from the official OKX Wallet
extension ID.

### Assessment

Observed. The email relies on the recipient clicking the installation link.

## T1555 — Credentials from Password Stores

### Tactic

Credential Access

### Description

Adversaries may search for common password-storage locations to obtain
credentials. [442][445]

### Evidence

The email promotes a crypto-wallet extension and encourages the recipient to
create or import a wallet.

A fraudulent wallet extension could potentially request or capture a wallet
recovery phrase or private key.

### Assessment

Potential. No credential theft was observed. This mapping represents a possible
impact if a malicious extension were installed.

## T1555.003 — Credentials from Web Browsers

### Tactic

Credential Access

### Description

Adversaries may obtain credentials from web browsers by reading browser-stored
files or using browser APIs. [444]

### Evidence

Browser extensions can request permissions that allow access to browser data.

A malicious extension could potentially access browser-stored credentials or
session data.

### Assessment

Potential. No browser credential access was observed. This mapping represents a
possible impact if a malicious extension were installed.

## T1005 — Data from Local System

### Tactic

Collection

### Description

Adversaries may collect data from a local system, including files and application
data.

### Evidence

A malicious wallet extension could potentially collect local wallet data,
configuration files, or recovery information.

### Assessment

Potential. No local data collection was observed. This mapping represents a
possible impact if a malicious extension were installed.

## Attack Chain Summary

```text
Phishing email (T1566)
→ Spearphishing link (T1566.002)
→ User clicks the installation link (T1204)
→ User installs the browser extension (T1204.001)
→ Potential credential or wallet-secret access (T1555)
→ Potential local data collection (T1005)
```

## Important Limitation

Only the email delivery and link behavior were observed.

The following were **not** observed:

- Extension installation
- Extension execution
- Credential access
- Wallet-secret access
- Local data collection
- Command-and-control activity
- Data exfiltration

Techniques marked as “Potential” should not be presented as confirmed attacker
behavior.

## Defensive Mapping

| Technique | Detection or Mitigation Idea |
|---|---|
| T1566 | Block sender domain and search mail logs for similar messages |
| T1566.002 | Block the emailed URL and inspect Chrome Web Store links |
| T1204 | Provide phishing-awareness training and restrict extension installation |
| T1204.001 | Alert on users clicking newly registered or mismatched extension links |
| T1555 | Restrict browser-extension permissions and monitor wallet-extension installs |
| T1555.003 | Monitor browser credential access and extension permission changes |
| T1005 | Monitor unusual access to wallet files and sensitive local data |

## Conclusion

The email maps to phishing, spearphishing-link, and user-execution techniques.

Credential-access and collection techniques are potential follow-on impacts, not
confirmed activity.

This distinction is important because the investigation did not observe extension
installation, execution, credential theft, or data exfiltration.
