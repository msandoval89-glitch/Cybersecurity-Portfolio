
# Suspicious URL Investigation

**Date:** November 28, 2026

**Investigation Type:** Threat Intelligence / Suspicious URL Analysis

**Target Domain:** 'getuprep[.]com'

**Tools Used:** VirusTotal, URLScan.io, OSINT, ChatGPT

## Background

While browsing Facebook, I came across a video advertising an IT certification training platform called Getu Test Prep. When I attempted to access the website through the provided link, Facebook displayed a warning about potential scams.

Rather than ignoring the warning, I decided to investigate the website using publicly available threat intelligence tools.

## Objective

The objective of this investigation was to identify potential indicators of phishing, malware distribution, suspicious redirects, or other malicious activity without directly accessing the website during the investigation.

## Methodology

### 1. Initial Research (OSINT)

Conducted online research with the assistance of ChatGPT to identify information about the company, its website, and its reputation. Very few independent reviews or third-party references were found, which prompted further investigation.

ChatGPT was also used to assist with interpreting scan results, identifying potential security concerns, and organizing the investigation findings. The URLScan.io and VirusTotal scans were conducted independently, and their results were used as the primary sources of evidence.

### 2. URL Analysis (URLScan.io)

Submitted the domain to URLScan.io to analyze the website remotely without exposing my local system to a potentially malicious website.

The following information was reviewed:

- Domain age
- Hosting infrastructure
- IP addresses
- HTTP requests
- External domain connections
- HTTPS and TLS certificate information
- URL redirects

### 3. Threat Intelligence Analysis (VirusTotal)

Submitted the URL to VirusTotal to determine whether any security vendors had classified the website as malicious, suspicious, or associated with phishing activity.

### 4. Correlation of Findings

Compared the results from URLScan.io, VirusTotal, and initial research to determine whether the available evidence supported the original security warning.

## Technical Findings

### Domain Reputation

The investigation began after Facebook displayed a general scam warning when attempting to follow the advertised link. The warning advised users to protect their personal information and exercise caution when accessing unfamiliar websites. However, it did not specifically identify the domain as malicious or explain why the warning was displayed.

Initial research revealed very little information about the website from independent sources. Further investigation using URLScan.io indicated that the domain was approximately one month old at the time of analysis.

The limited reputation data could be attributed to the age of the domain and may have contributed to Facebook displaying the warning. However, neither the age of the domain nor the warning itself provided sufficient evidence to classify the website as malicious.

The warning was reproduced and a screenshot was collected as supporting evidence before proceeding with the final assessment.

<img src="Evidence/Facebook-Security-Warning.jpg" alt="Facebook Security Warning" width="350">

*Figure 1: Facebook security warning displayed when attempting to access the advertised website.*

### URLScan.io Analysis

The remote scan returned the following results:

| Indicator | Result |
|---|---|
| Primary IP Address | '104.21.91[.]71` |
| Secondary IP Address | '104.16.79[.]73` |
| Network Provider | Cloudflare |
| Autonomous System Number | AS13335 |
| HTTP Requests | 13 |
| Contacted Domains | 2 |
| HTTPS Usage | 100% |
| Cookies Detected | 0 |
| TLS Certificate Issuer | WE1 |
| Certificate Issue Date | October 16, 2026 |
| URLScan Verdict | No classification |

Both IP addresses were associated with Cloudflare's network. The only external domain contacted during the scan was associated with Cloudflare's analytics service.

The scan also identified an HTTP-to-HTTPS upgrade on the same domain. No suspicious redirects or external connections were observed during the scan.

<img src="Evidence/URLScan-01.png" alt="URLScan Investigation Summary" width="750">

*Figure 2: URLScan.io investigation summary.*

<img src="Evidence/URLScan-06.png" alt="URLScan HTTP Transaction Analysis" width="750">

*Figure 3: HTTP transactions showing requested resources, response codes, and destination IP addresses.*

### VirusTotal Analysis

The URL was submitted to VirusTotal to check for known associations with malware, phishing, and other malicious activity.

VirusTotal returned a detection score of 0/93. Of the 93 security vendors, 58 classified the URL as clean and 35 returned unrated results. No vendors classified the URL as malicious or suspicious.

Security vendors reporting clean results included:

- Google Safe Browsing
- Bitdefender
- Fortinet
- Kaspersky
- Sophos
- OpenPhish
- PhishTank

These results reduced the initial level of suspicion. However, the absence of detections does not guarantee that a website is safe, particularly when investigating a recently registered domain with limited reputation data.

<img src="Evidence/VirusTotal-03.png" alt="VirusTotal Detection Results" width="750">

*Figure 4: VirusTotal detection score of 0/93 and individual security vendor classifications.*

<img src="Evidence/VirusTotal-04.png" alt="VirusTotal Vendor Classifications" width="750">

*Figure 5: Additional security vendor results showing clean and unrated classifications.*

## Risk Assessment

Based on the information collected, no immediate indicators of malicious activity were identified during the investigation.

Although the domain was recently registered and had limited reputation data, neither URLScan.io nor the reviewed VirusTotal results provided evidence of malware distribution, phishing, or suspicious network activity.

The remaining concerns include:

- Limited domain history and reputation data
- Lack of independent third-party reviews
- Unverified claims regarding certification vendor accreditation
- Unknown security of registration and payment systems

The observed cybersecurity risk appears low based on the available evidence. However, the legitimacy of the business and the security of its registration and payment systems have not been established.

## Investigation Limitations

The investigation was limited to publicly available information and remote URL analysis tools.

Authenticated portions of the website, payment processing, and downloadable content were not tested. The exact reason Facebook displayed the security warning could not be determined.

Additionally, automated security tools may not detect newly established threats or malicious activity that occurs outside the scope of a scan.

## Conclusion

The investigation did not reveal sufficient evidence to classify the website as malicious. No malicious classifications were observed in the VirusTotal results reviewed, and URLScan.io returned no classification.

The original Facebook warning was a reasonable cause for investigation, but the available evidence did not substantiate the initial suspicion.

Further verification of the business and its services is recommended before providing personal or financial information.

## Supporting Evidence

### Original Scan Reports

- [URLScan.io Investigation Report](https://urlscan.io/result/01a223c5-cc5d-7526-9205-d94859482ba5/)
- [VirusTotal Investigation Report](https://www.virustotal.com/gui/url/16cfeeffbe7910c0b921cf2be121e716fdea29f6919d9bec0bddeb455b0cfbce/detection)

### Evidence Collection

A total of 17 screenshots were collected during the investigation. Selected screenshots are displayed throughout this report, with the complete collection available in the evidence directory.

[View Complete Evidence Collection](Evidence/)
