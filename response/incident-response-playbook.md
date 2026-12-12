# Incident Response Playbook

## Incident Type

Suspicious crypto-wallet browser-extension distribution email impersonating or
promoting OKX Web3 Wallet.

## Scope

This playbook applies when a user receives, clicks, or installs an extension from
a suspicious email that promotes a crypto-wallet browser extension.

## Severity

| Factor | Rating |
|---|---|
| Initial severity | Medium |
| Escalation trigger | Confirmed extension installation or wallet-secret exposure |
| Escalated severity | High |

## Phase 1: Preparation

### Preventive Controls

- Enable SPF, DKIM, and DMARC enforcement for owned domains.
- Enable phishing and impersonation protection in the email gateway.
- Restrict browser-extension installation to approved extensions.
- Maintain an inventory of approved browser extensions.
- Enable endpoint detection and response on user workstations.
- Provide phishing-awareness training focused on crypto scams.
- Establish a process for reporting suspicious emails.

### Required Information

Before responding, gather:

- Recipient mailbox
- Sender address
- Sender domain
- Sending IP addresses
- Subject line
- Message-ID
- Embedded URLs
- Browser-extension IDs
- Whether the user clicked the link
- Whether the user installed the extension
- Whether the user entered a wallet recovery phrase

## Phase 2: Detection and Analysis

### Detection Sources

- User report
- Email-gateway alert
- Endpoint-detection alert
- Browser-extension inventory
- Web-proxy logs
- Mail-log search
- Threat-intelligence match

### Analysis Steps

1. Preserve the original email as an `.eml` file.
2. Extract the full headers.
3. Check SPF, DKIM, and DMARC results.
4. Compare the sender domain with the promoted brand domain.
5. Extract all URLs and extension IDs.
6. Compare the emailed extension ID with the official extension ID.
7. Search VirusTotal for the sender domain and sending IPs.
8. Submit the URL to urlscan.io.
9. Search mail logs for other recipients.
10. Search endpoint or browser-extension inventory for the extension ID.
11. Determine whether the user clicked the link.
12. Determine whether the user installed the extension.
13. Determine whether the user entered a wallet recovery phrase or private key.

### Key Questions

- Did the user receive the email?
- Did the user click the link?
- Did the user install the extension?
- Did the user create or import a wallet?
- Did the user enter a recovery phrase or private key?
- Did the user sign any wallet transaction?
- Are other users affected?

## Phase 3: Containment

### Email Containment

- Quarantine the message.
- Purge the message from affected mailboxes.
- Block the sender address.
- Block the sender domain.
- Block the sending IP addresses.
- Block the embedded URL.
- Create a mail-flow rule to prevent similar messages.

### Endpoint Containment

- Identify workstations with the extension installed.
- Disable the extension through browser policy.
- Isolate affected workstations if compromise is suspected.
- Preserve browser history and extension data for investigation.

### Account Containment

- Revoke active sessions if credential exposure is suspected.
- Reset passwords if credential theft is suspected.
- Enforce multi-factor authentication.
- Review recent account activity.

### Wallet Containment

- Advise the user not to use the affected browser profile for wallet access.
- Advise the user not to enter a recovery phrase or private key.
- If a recovery phrase was entered, advise the user to transfer remaining funds
  to a new wallet created on a trusted device.
- Preserve transaction history and wallet addresses for investigation.

## Phase 4: Eradication

- Remove the extension from affected browsers.
- Remove any associated browser profiles or persistent data if directed by
  security policy.
- Remove malicious mail-flow rules.
- Remove unauthorized inbox rules created by an attacker.
- Remove any related scheduled tasks, startup entries, or persistence mechanisms
  if compromise is identified.
- Reset compromised credentials.
- Revoke compromised sessions or tokens.
- Patch or reconfigure systems that allowed the installation.

## Phase 5: Recovery

- Restore normal browser configuration.
- Confirm that approved extensions are installed and unauthorized extensions are
  removed.
- Confirm that email filtering is working.
- Confirm that affected users can access required services.
- Monitor for repeated phishing attempts.
- Monitor for unusual wallet or account activity.
- Confirm that no persistence remains.

## Phase 6: Post-Incident Activity

### Lessons Learned

- How did the email bypass existing controls?
- Did the user receive adequate phishing-awareness training?
- Were browser-extension restrictions effective?
- Was the response timely?
- Were logs sufficient to determine user impact?
- Were detection rules effective?

### Documentation

Update the incident record with:

- Timeline
- Affected users
- Indicators
- Actions taken
- Evidence collected
- Root cause
- Lessons learned
- Recommended improvements

## Communication Plan

| Audience | Information to Share |
|---|---|
| Affected user | What happened and what actions to take |
| Security team | Technical indicators and scope |
| IT team | Containment and remediation actions |
| Management | Business impact and status |
| Legal or privacy team | Whether personal or financial data was exposed |

## Escalation Criteria

Escalate to a high-severity incident if:

- A user installed the extension.
- A user entered a wallet recovery phrase or private key.
- A wallet transaction was signed.
- Funds were transferred.
- Multiple users received the email.
- Multiple users installed the extension.
- Credential theft is suspected.
- The sender infrastructure is linked to other active campaigns.

## Evidence to Preserve

- Original `.eml` file
- Full email headers
- Email body in plain text and HTML
- Screenshots of the email
- URL analysis results
- VirusTotal results
- Browser history
- Extension installation records
- Endpoint logs
- Mail-gateway logs
- User interview notes

## Roles and Responsibilities

| Role | Responsibility |
|---|---|
| SOC analyst | Triage, analysis, IOC extraction, and escalation |
| Email administrator | Quarantine, purge, and block indicators |
| Endpoint administrator | Identify and remove the extension |
| Identity administrator | Reset credentials and revoke sessions |
| Incident commander | Coordinate response and communication |
| User | Report the email and avoid further interaction |

## Conclusion

This playbook provides a structured response for a suspicious crypto-wallet
extension email.

The most important response actions are to quarantine the email, block the
indicators, determine whether any user installed the extension, and determine
whether any wallet recovery phrase or private key was exposed.
