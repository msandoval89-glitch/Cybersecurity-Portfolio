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

---

## IP Address and Infrastructure Analysis

During the examination of the email headers, the IP address `16.192.199.0` was identified in the Received header associated with the SMTP submission to Gmail. Further investigation was conducted using VirusTotal, AbuseIPDB, and IPinfo to determine the reputation of the IP address and identify the infrastructure associated with it.

### VirusTotal Analysis

VirusTotal reported that none of the 92 listed security vendors had flagged the IP address as malicious. However, many of the vendors had not assigned a classification to the IP address at the time of the investigation.

![VirusTotal IP address detection results](Evidence/VirusTotal1.png)

*Figure 7: VirusTotal reputation analysis of the SMTP submission IP address showing 0/92 malicious detections and numerous unrated security vendors.*

The IP address was associated with Amazon.com, Inc. under autonomous system AS16509. Historical WHOIS information also contained records associated with Hewlett Packard Enterprise Company. This information was compared against the findings from IPinfo and AbuseIPDB to better identify the infrastructure associated with the email.

![VirusTotal IP address details](Evidence/VirusTotal3.png)

*Figure 8: VirusTotal network information and WHOIS records associated with the SMTP submission IP address.*

![VirusTotal historical WHOIS records](Evidence/VirusTotal4.png)

*Figure 9: Historical WHOIS records identifying Hewlett Packard Enterprise Company in an earlier registration record.*

### AbuseIPDB Analysis

AbuseIPDB reported no previous abuse reports for the IP address and assigned it an abuse confidence score of 0%. The IP address was identified as belonging to Amazon hosting infrastructure located in Stockholm, Sweden.

The absence of previous abuse reports does not establish that the IP address was not involved in malicious activity.

![AbuseIPDB reputation results](Evidence/AbuselPDB.png)

*Figure 10: AbuseIPDB results showing no reported abuse and an abuse confidence score of 0%.*

### IPinfo Analysis

IPinfo was used to further examine the network ownership, hostname, geographical location, and infrastructure classification of the IP address.

| Property | Finding |
| --- | --- |
| IP Address | 16.192.199.0 |
| Organization | Amazon.com, Inc. |
| ASN | AS16509 |
| Hostname | ec2-16-192-199-0.eu-north-1.compute.amazonaws.com |
| Network Route | 16.192.128.0/17 |
| Infrastructure Type | Cloud Hosting |
| Geographical Location | Stockholm, Sweden |
| AWS Region | eu-north-1 |

![IPinfo infrastructure and geolocation results](Evidence/IPinfo1.png)

*Figure 11: IPinfo results identifying the IP address as Amazon cloud infrastructure geographically associated with Stockholm, Sweden.*

IPinfo detected hosting infrastructure but did not identify the IP address as a VPN, proxy, Tor exit node, or relay.

![IPinfo network classification](Evidence/IPinfo2.png)

*Figure 12: IPinfo network and anonymization results confirming the hosting classification of the IP address.*

### Infrastructure Findings

The results obtained from the three sources were consistent with the Amazon EC2 hostname identified within the original email headers. Although the IP address had no recorded malicious detections or abuse reports, the email headers established its association with the SMTP submission of the suspicious message.

The geographical location of the hosting infrastructure does not establish the physical location or identity of the individual responsible for sending the email.

---

## Embedded URL Analysis

Examination of the original email identified hyperlinks directing recipients to HTML files hosted through GitHub Pages. The URLs were investigated using VirusTotal and urlscan.io without directly interacting with the hyperlinks in the original email.

### Domain Reputation

An initial reputation check was performed on the GitHub Pages subdomain using VirusTotal. None of the 92 listed security vendors had flagged the subdomain as malicious, although numerous vendors had not assigned a classification.

![GitHub Pages domain reputation](Evidence/VirusTotalURLScan3.png)

*Figure 13: VirusTotal reputation results for the GitHub Pages subdomain showing no malicious detections.*

Further examination of the domain identified multiple IPv4 and IPv6 addresses and a wildcard TLS certificate issued by Let's Encrypt for `*.github.io`.

![GitHub Pages DNS and certificate information](Evidence/VirusTotalURLScan4.png)

*Figure 14: DNS records and wildcard TLS certificate associated with the GitHub Pages hosting infrastructure.*

The use of established hosting infrastructure and a valid TLS certificate did not establish the legitimacy of the content hosted on the subdomain.

### Root URL Analysis

The root URL was submitted to urlscan.io to examine its behavior and identify the associated hosting infrastructure. The scan returned an HTTP 404 status code and displayed a GitHub Pages site-not-found message.

![GitHub Pages root URL scan](Evidence/URLscan.io1.png)

*Figure 15: urlscan.io results showing an HTTP 404 response from the root URL.*

Rather than concluding that the website was inactive, the investigation continued by examining the individual HTML files referenced within the email.

### Individual HTML File Analysis

The two HTML files were submitted individually to VirusTotal and urlscan.io. Unlike the root URL, both files returned an HTTP 200 status code, indicating that the requested resources were successfully retrieved.

| Resource | HTTP Status | VirusTotal Detections | Response Body Length |
| --- | --- | --- | --- |
| Root URL | 404 | Not applicable | Not applicable |
| 1.html | 200 | 1/93 | 608 bytes |
| 2.html | 200 | 0/93 | 468 bytes |

The first HTML file was classified as phishing by LevelBlue, while the second file received no malicious detections. Both files were assigned the `meta-redirect` tag by VirusTotal.

![VirusTotal analysis of the first HTML file](Evidence/VirusTotalURLScan6.png)

*Figure 16: VirusTotal analysis of 1.html showing one malicious detection, an HTTP 200 response, and a meta-redirect classification.*

![VirusTotal phishing detection](Evidence/VirusTotalURLScan7.png)

*Figure 17: LevelBlue identifying the first HTML file as phishing.*

![VirusTotal analysis of the second HTML file](Evidence/VirusTotalURLScan11.png)

*Figure 18: VirusTotal analysis of 2.html showing no malicious detections despite the presence of a meta-redirect classification.*

### URL Analysis Findings

The differences between the root URL and the individual HTML files demonstrated the importance of examining complete URL paths rather than relying exclusively on domain-level analysis.

Although the GitHub Pages root URL returned a site-not-found message, both HTML files remained accessible at the time of the investigation. The blank page screenshots, small HTML response sizes, and meta-redirect classifications warranted further examination of the underlying source code.

---

## JavaScript and Redirect Analysis

Although the automated scans successfully retrieved both HTML files, neither scan completed a redirect to an external website. To better understand the intended behavior of these files, I manually examined the HTTP response bodies captured by urlscan.io.

### Analysis of 1.html

The first HTML file contained a meta-refresh instruction and JavaScript responsible for constructing an external destination URL.

Examination of the JavaScript identified the following behavior:

- Retrieval of the current browser URL.
- Extraction of information contained within the URL fragment.
- Rearrangement of extracted values into URL query parameters.
- Construction of an external destination URL.
- Browser redirection using `document.location.href`.

The external destination identified within the JavaScript was `www.wevlin[.]com`.

![JavaScript response from 1.html](Evidence/1.html%20Response.png)

*Figure 19: HTTP response body containing JavaScript designed to extract URL fragment values and construct an external destination.*

The use of URL fragments is particularly noteworthy because fragment values are processed by the browser and are not included in standard HTTP requests to the server.

The URL submitted for analysis did not contain the original fragment values. This limited the ability of the automated scan to reproduce the intended redirect behavior.

### Analysis of 2.html

The second HTML file contained a similar JavaScript structure. However, rather than dynamically constructing the destination using extracted values, the script specified a predefined external destination.

The destination identified within the second response was `www.elvisk[.]com`.

![JavaScript response from 2.html](Evidence/2.html%20Response.png)

*Figure 20: HTTP response body containing JavaScript specifying a predefined external redirect destination.*

Although the destination was predefined, the script still attempted to process the URL fragment before reaching the redirection instruction.

### Redirect Analysis Findings

| Property | 1.html | 2.html |
| --- | --- | --- |
| Client-side JavaScript | Present | Present |
| Meta-refresh instruction | Present | Present |
| URL fragment processing | Present | Present |
| Destination construction | Dynamic | Predefined |
| External destination | `wevlin[.]com` | 	`elvisk[.]com` |
| VirusTotal detections | 1/93 | 0/93 |
| External redirect completed during initial scans | No | No |

Manual examination of the HTTP response bodies revealed two external destinations that were not reached during the initial automated scans.

The presence of client-side redirection and URL fragment processing demonstrates why automated reputation results alone were insufficient to determine the intended behavior of these resources.

---

## External Destination Reputation Analysis

Following the identification of two external destinations within the JavaScript response bodies, further investigation was conducted using VirusTotal to evaluate their reputation and associated infrastructure.

### `wevlin[.]com`

The first external destination was identified within the JavaScript responsible for dynamically constructing a redirect URL using values extracted from the original URL fragment.

The VirusTotal report for the HTTP root URL, dated September 16, 2026, showed that 1 of 91 security vendors classified the URL as malicious.

![Wevlin VirusTotal summary](Evidence/VirusTotal%20wevlin1.png)

*Figure 21: VirusTotal summary displaying the website's performance tracking platform and URL reputation results.*

The following information was identified during the investigation:

| Property | Finding |
| --- | --- |
| Security vendor detections | 1/91 |
| Detecting vendor | Bfore.Ai PreCrime |
| Classification | Malicious |
| Serving IP address | 104.21.12.98 |
| Infrastructure | Cloudflare |
| HTTP response status | 200 OK |
| Website title | Performance Marketing Platform |
| First VirusTotal submission | August 28, 2026 |
| Last analysis | September 16, 2026 |

![Wevlin security vendor detections](Evidence/VirusTotal%20wevlin3.png)

*Figure 22: VirusTotal detection results identifying Bfore.Ai PreCrime as the vendor that classified the HTTP URL as malicious.*

Further examination of the HTTP response identified the use of Cloudflare infrastructure and an HTTP-to-HTTPS redirect.

![Wevlin HTTP response details](Evidence/VirusTotal%20wevlin5.png)

*Figure 23: HTTP response details, serving IP address, and redirection history associated with `www.wevlin[.]com`.*

The website's advertised performance tracking functionality, combined with the dynamically constructed query parameters identified during JavaScript analysis, suggests that this destination may have been used for campaign tracking or traffic distribution.

However, the investigation did not establish whether the service knowingly participated in the phishing campaign or whether it was being used by a third party.

The specific campaign destination and any subsequent redirects remain unconfirmed.

### `elvisk[.]com`

The second external destination was identified within the predefined redirect URL contained in 2.html.

Unlike the first destination, multiple security vendors explicitly classified this domain as phishing.

![Elvisk VirusTotal detections](Evidence/VirusTotal%20elvisk1.png)

*Figure 24: VirusTotal detection results showing five security vendors classifying `www.elvisk[.]com` as phishing.*

| Security Vendor | Classification |
| --- | --- |
| BitDefender | Phishing |
| ESET | Phishing |
| G-Data | Phishing |
| Lionic | Phishing |
| VIPRE | Phishing |
| Fortinet | Spam |
| alphaMountain.ai | Spam |
| Gridinsoft | Suspicious |

Further examination of the domain identified the following infrastructure and registration information:

| Property | Finding |
| --- | --- |
| Security vendor detections | 5/92 |
| Root domain detections | 8/92 |
| Registrar | Dynadot Inc. |
| Domain creation date | September 9, 2026 |
| Domain expiration date | September 9, 2027 |
| Last recorded DNS address | 185.53.179.149 |
| Certificate issuer | Google Trust Services |
| DNSSEC | Unsigned |

![Elvisk domain and certificate information](Evidence/VirusTotal%20elvisk3.png)

*Figure 25: DNS records, TLS certificate information, and domain reputation results for `www.elvisk[.]com`.*

![Elvisk WHOIS information](Evidence/VirusTotal%20elvisk4.png)

*Figure 26: WHOIS records identifying the domain registrar and registration dates.*

The domain was registered 48 days before the phishing email was received. While a recently registered domain does not independently establish malicious intent, its age is noteworthy when combined with the phishing classifications and its association with the JavaScript redirect.

### Historical DNS Analysis

VirusTotal's passive DNS records identified three IP addresses previously associated with `www.elvisk[.]com`.

| Resolution Date | IP Address |
| --- | --- |
| September 9, 2026 | 172.67.173.26 |
| September 9, 2026 | 104.21.63.237 |
| November 2, 2026 | 185.53.179.149 |

![Elvisk passive DNS records](Evidence/VirusTotal%20elvisk5.png)

*Figure 27: Historical DNS resolutions, associated root domain reputation, and certificate history.*

The historical records indicate that the domain previously resolved to Cloudflare infrastructure before a different IP address was recorded in November.

The reason for this change could not be established during the investigation.

### External Destination Findings

The discovery of these external destinations provided additional context that was not apparent from the initial automated scans of the GitHub Pages resources.

Although 2.html received no malicious detections from VirusTotal, manual examination of its JavaScript identified a redirect destination that five security vendors explicitly classified as phishing.

These findings demonstrate the importance of examining underlying website behavior rather than relying exclusively on URL and domain reputation scores.

The evidence further supports the classification of the original email as phishing with high confidence. However, the ultimate campaign objective, including potential credential theft, financial fraud, or personal information collection, remains unconfirmed.

Both external destinations were selected for further reputation and infrastructure analysis.

---

## Campaign Infrastructure and Attack Flow

The investigation identified multiple layers of infrastructure associated with the phishing email. Rather than directing recipients immediately to an external destination, the embedded hyperlinks utilized GitHub Pages as an intermediate hosting platform.

The HTML resources hosted on GitHub Pages contained JavaScript responsible for redirecting recipients to two separate external destinations.

### Observed Infrastructure

| Infrastructure | Identified Role |
| --- | --- |
| Amazon EC2 | SMTP submission infrastructure |
| Gmail | Email delivery and authentication |
| GitHub Pages | Intermediate redirect page hosting |
| Fastly | Content delivery infrastructure supporting GitHub Pages |
| `wevlin[.]com` | External destination associated with performance marketing and tracking |
| `elvisk[.]com` | External destination flagged by multiple security vendors for phishing |

### Reconstructed Attack Flow

```mermaid
flowchart TD
    A[Amazon EC2 SMTP Submission] --> B[Gmail Delivery Infrastructure]
    B --> C[Walmart Impersonation Email]
    C --> D[Recipient Interaction with Embedded Links]
    D --> E[GitHub Pages]
    E --> F[1.html]
    E --> G[2.html]
    F --> H[Dynamic JavaScript Redirect]
    G --> I[Predefined JavaScript Redirect]
    H --> J[wevlin dot com]
    I --> K[elvisk dot com]
    J -.-> L[Ultimate Destination or Objective Unconfirmed]
    K -.-> L
```

*Figure 28: Reconstructed phishing campaign flow based on email header analysis, HTTP transactions, and manual examination of JavaScript redirect behavior. Recipient interaction and successful external redirection were not observed, and the ultimate campaign objective remains unconfirmed.*

---

## Indicators of Compromise (IOCs)

The following indicators were identified through email header analysis, IP and domain reputation checks, automated URL scanning, and manual examination of HTTP response bodies.

All domains and IP addresses have been defanged to prevent accidental interaction with potentially malicious infrastructure.

| Indicator | Type | Observed Role | Assessment |
| --- | --- | --- | --- |
| `16[.]192[.]199[.]0` | IPv4 Address | SMTP submission infrastructure | Associated infrastructure |
| `mail[.]rcavoneqcqcxil[.]me` | Hostname | SMTP hostname identified in email headers | Suspicious |
| `tloplquvrfalmqk[.]github[.]io` | Subdomain | Intermediate redirect hosting | Suspicious |
| `tloplquvrfalmqk[.]github[.]io/atyhdsdfvbnqx/1.html` | URL | Dynamic JavaScript redirect | Phishing-associated |
| `tloplquvrfalmqk[.]github[.]io/atyhdsdfvbnqx/2.html` | URL | Predefined JavaScript redirect | Phishing-associated |
| `www[.]wevlin[.]com` | Domain | External redirect destination | Suspicious |
| `www[.]elvisk[.]com` | Domain | External redirect destination | Flagged for phishing |
| `185[.]53[.]179[.]149` | IPv4 Address | Recorded DNS resolution for elvisk | Associated infrastructure |

### Supporting Infrastructure

The following IP addresses were identified during DNS and HTTP transaction analysis.

| IP Address | Associated Infrastructure |
| --- | --- |
| `185[.]199[.]108[.]153` | GitHub Pages / Fastly |
| `185[.]199[.]109[.]153` | GitHub Pages / Fastly |
| `185[.]199[.]110[.]153` | GitHub Pages / Fastly |
| `185[.]199[.]111[.]153` | GitHub Pages / Fastly |
| `104[.]21[.]12[.]98` | Cloudflare / wevlin |
| `172[.]67[.]173[.]26` | Historical DNS resolution for elvisk |
| `104[.]21[.]63[.]237` | Historical DNS resolution for elvisk |

These IP addresses are documented for investigative context rather than classified as independently malicious indicators. Several belong to shared hosting or content delivery infrastructure that may also support legitimate websites.

Blocking entire hosting providers or shared IP addresses based solely on their association with this investigation could result in unintended disruption of legitimate services.

---

## Final Assessment

**Classification:** Phishing - High Confidence

The evidence collected throughout this investigation supports the classification of the email as a phishing attempt impersonating Walmart. The use of a fraudulent gift card giveaway, an unrelated sender address, and a misleading subject line provided the initial indications of phishing.

Further examination identified inconsistencies within the email headers, unrelated content within the email source, and the use of GitHub Pages to host intermediate redirect pages.

Although SPF, DKIM, and DMARC authentication passed, these results did not establish that the sender was affiliated with Walmart or that the contents of the email were legitimate.

Automated URL analysis provided limited indications of malicious activity. However, manual examination of the HTTP response bodies identified two external redirect destinations, one of which was explicitly classified as phishing by multiple security vendors.

The combined evidence supports a high-confidence phishing classification. However, the ultimate objective of the campaign remains unconfirmed.

## Recommended Mitigation and Response

If this email were identified within an organizational environment, the following actions would be recommended:

- Quarantine the original email.
- Search available email logs for additional messages containing the identified sender address, subject line, or campaign-specific URLs.
- Block confirmed malicious URLs and evaluate associated domains for targeted blocking.
- Review DNS, proxy, and endpoint logs for potential communication with the identified external destinations.
- Identify whether any recipients interacted with the embedded hyperlinks.
- If recipient interaction is confirmed, determine whether credentials or personal information may have been submitted.
- Reset affected credentials and revoke active sessions if credential exposure is identified.
- Report the phishing activity to the appropriate hosting providers.
- Preserve the original email and collected evidence for further investigation.

Blocking shared infrastructure associated with Amazon, GitHub Pages, Fastly, or Cloudflare is not recommended without additional evidence of malicious activity specific to those resources.

## Investigation Limitations

Several limitations were identified during this investigation:

- The original email was received approximately five weeks before the investigation was conducted. Infrastructure and reputation information may have changed during that period.
- Potentially recipient-specific URL fragment values were excluded from external URL submissions.
- Automated scans did not complete the intended external redirects.
- Restrictions associated with a newly created urlscan.io account prevented additional scans from being conducted.
- Some security vendors had not classified the investigated IP addresses, domains, or URLs.
- Some external destination reputation results were based on previously collected analysis rather than newly completed scans.
- The ultimate landing page and campaign objective could not be confirmed.
- The identity and physical location of the individual or group responsible could not be established.

No credentials or personal information were submitted to the identified websites during the investigation.

---

**Investigation Status:** Complete

**Final Classification:** Phishing - High Confidence
