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

---

## Email Authentication and Header Analysis

### Email Authentication

The original email was examined using Gmail's "Show original" feature. Despite the suspicious nature of the email, all three email authentication mechanisms returned passing results.

| Authentication Mechanism | Result |
|---|---|
| SPF | Pass |
| DKIM | Pass |
| DMARC | Pass |

The authentication results established that the message passed Gmail's sender domain authentication checks. However, these results did not establish that the sender was affiliated with Walmart or that the contents of the email were legitimate.

![Email authentication results](Evidence/Email-Authentication.png)

*Figure 3: Gmail authentication results showing successful SPF, DKIM, and DMARC checks.*

### Email Header Analysis

Further examination of the original message revealed several inconsistencies within the email headers. The SMTP submission header also provided information about the infrastructure used to deliver the message.

| Header or Property | Finding |
|---|---|
| SMTP submission IP | 16.192.199.0 |
| Gmail relay IP | 209.85.220.41 |
| SMTP client hostname | mail.rcavoneqcqcxil[.]me |
| Reverse DNS hostname | ec2-16-192-199-0.eu-north-1.compute.amazonaws.com |
| SMTP submission protocol | ESMTPSA |
| TLS version | TLS 1.0 |
| Mailing software | PHPMailer 6.9.2 |
| Additional mailing software | AWeber Composer 2.72.4 |

Several abnormalities were identified during the header analysis:

- Inconsistent sender addresses and identities.
- A malformed original date field.
- Unpopulated template placeholders.
- Conflicting X-Mailer headers.
- References to multiple email marketing platforms.
- A misspelled Content-Transfer-Encoding header.
- A message ID containing an apparent placeholder.

While some of these characteristics may occur in legitimate automated email systems, the combination of inconsistencies raised additional concerns regarding the origin and legitimacy of the message.

![Highlighted email headers](Evidence/Email-Headers-1.png)

*Figure 4: Email headers showing authentication results, SMTP submission infrastructure, and suspicious sender information.*

![Additional highlighted email headers](Evidence/Email-Headers-2.png)

*Figure 5: Additional header inconsistencies, including conflicting sender identities, mailing software, and malformed header fields.*

### Potential Spam-Filter Evasion

During examination of the original email source, a substantial amount of unrelated educational content was identified following the closing HTML body and document tags. The content referenced community education, professional development, and educational programs offered by Rock Valley College.

The same content was repeated following MIME boundary markers and had no apparent connection to the advertised Walmart giveaway.

The inclusion of unrelated benign content may indicate an attempt at Bayesian poisoning, a technique involving the insertion of legitimate-looking text into spam messages to influence content-based filtering.

Although the presence of this content was confirmed, its intended purpose and effectiveness in bypassing spam filters could not be independently verified.

![Potential Bayesian poisoning](Evidence/Email-Headers-3.png)

*Figure 6: Unrelated educational content appearing after the closing HTML tags and repeated following MIME boundary markers, indicating possible spam-filter evasion.*
