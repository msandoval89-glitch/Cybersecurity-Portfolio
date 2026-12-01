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
