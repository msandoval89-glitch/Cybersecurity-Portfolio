# Phishing Email Investigation - Walmart Impersonation

## Overview

On December 1, 2026, I conducted an investigation into a suspicious email received on October 27, 2026. The email advertised a Walmart Thanksgiving giveaway offering a $500 gift card. While there were several noticeable signs of phishing within the email itself, I wanted to investigate the underlying infrastructure and determine where the embedded links were intended to take the recipient.

The investigation included email header analysis, IP and domain reputation checks, HTTP response analysis, and examination of JavaScript used to redirect recipients to external websites. Further investigation identified two external domains with malicious reputation indicators that were not reached during the initial automated URL scans.

## Investigation Objectives

- Identify social engineering techniques.
- Examine email authentication and delivery infrastructure.
- Identify suspicious email header inconsistencies.
- Investigate potential spam-filter evasion techniques.
- Analyze embedded URLs and associated infrastructure.
- Examine client-side JavaScript and redirect behavior.
- Identify and document indicators of compromise (IOCs).
- Determine whether the evidence supports a phishing classification.

## Tools Used

| Tool | Purpose |
|---|---|
| Gmail | Original email and header collection |
| Microsoft Defender | Preliminary file safety scan |
| VirusTotal | IP, domain, and URL reputation analysis |
| AbuseIPDB | IP abuse history |
| IPinfo | IP ownership, ASN, and geolocation |
| urlscan.io | HTTP transactions, website behavior, and response analysis |
| ChatGPT | Research assistance, evidence interpretation, and documentation support |

## Investigation Summary

| Property | Finding |
|---|---|
| Email received | October 27, 2026 |
| Investigation date | December 1, 2026 |
| Impersonated organization | Walmart |
| Social engineering technique | Fraudulent gift card giveaway |
| Email authentication | SPF, DKIM, and DMARC passed |
| SMTP submission infrastructure | Amazon EC2 |
| Intermediate web hosting | GitHub Pages |
| Redirect mechanism | Client-side JavaScript |
| Potential spam-filter evasion | Bayesian poisoning |
| Classification | Phishing - High Confidence |
| Ultimate campaign objective | Unconfirmed |

---

## Initial Email Analysis

The email was identified during a review of my personal inbox. It advertised a Thanksgiving giveaway using Walmart branding and offered recipients a chance to win a $500 gift card.

Several suspicious characteristics were identified during the initial inspection:

- The sender used a personal Gmail address rather than an official Walmart domain.
- The sender's display name had no apparent association with Walmart.
- The subject line, "Re: thank you," gave the appearance of an existing email conversation.
- The email used a generic greeting rather than addressing the recipient by name.
- Walmart branding was used to establish credibility.
- The promise of a $500 gift card provided a financial incentive to interact with the email.
- Language such as "Don't miss out" was used to create a sense of urgency.

These characteristics were consistent with social engineering techniques commonly associated with phishing campaigns.

![Original phishing email](Evidence/Initial-Email.png)

*Figure 1: Original email displaying Walmart branding, a $500 gift card incentive, and an unrelated sender address.*

### Evidence Collection and Handling

The original email was downloaded from Gmail as an EML file for static analysis. A preliminary scan was performed using Microsoft Defender, which reported no detected threats.

The absence of malware detections did not establish that the email was safe, as phishing campaigns do not necessarily require malicious attachments or executable files.

The original email was examined without opening its embedded hyperlinks directly. Personal information and potentially recipient-specific tracking identifiers were excluded from publicly shared evidence and external URL submissions where applicable.

![Microsoft Defender scan results](Evidence/Defender-Scan.png)

*Figure 2: Microsoft Defender custom scan completed with no threats detected. The absence of malware detections does not rule out phishing activity.*
