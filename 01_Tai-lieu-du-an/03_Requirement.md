![](../assets/Requirement Document_img001.png)

---

International School

CAPSTONE PROJECT 1

CMU-CS 450

Requirement Document

Version 2.0

Date: December 15th, 2025

Machine Learning-Enhanced Multi-Layer Phishing Detection System

Submitted by

CINE.07

Thuong, Huynh Sy

Minh, Nguyen Quang

Quyen, Nguyen Tu

Approval of Mentor:

Name Signature                     Date

MSc Thach, Ban Tran

---

**PROJECT INFORMATION**

| Field | Details |
|-------|--------|
| Project Acronym | PhishLens |
| Project Title | Machine Learning-Enhanced Multi-Layer Phishing Detection System |
| Start Date | 18 August 2025 |
| End Date | 15 December 2025 |
| Lead Institution | International School, Duy Tan University |
| Project Mentor | Thach, Tran Ban, MSc |
| Scrum Master / Project Leader | Thuong, Huynh Sy (huynhsithuong1905@gmail.com) |
| Partner Organization | Duy Tan University |

**TEAM MEMBERS**

| ID | Name | Email | Tel |
|----|------|-------|-----|
| 28219005533 | Thuong, Huynh Sy | huynhsithuong1905@gmail.com | +84 703 385 474 |
| 28219102052 | Minh, Nguyen Quang | minhkpka20016@gmail.com | +84 828 435 996 |
| 28201205213 | Quyen, Nguyen Tu | tuquyen9404@gmail.com | +84 832 180 083 |

**REVISION HISTORY**

| Version | Date | Comments | Author | Approval |
|---------|------|----------|--------|----------|
| 1.0 | October 29th, 2025 | Initial Release | All members | x |
| 2.0 | December 15th, 2025 | Official Document | All Members | x |
TABLE OF CONTENTS
|---|
[1. INTRODUCTION](#introduction)  
[1.1. Purpose of Requirement Document](#purpose-of-requirement-document)  
[1.2. Project Overview](#project-overview)  
[1.3. Current Challenges and Context](#current-challenges-and-context)  
[2. REQUIREMENTS COLLECTION AND ANALYSIS](#requirements-collection-and-analysis)  
[2.1. Collecting Requirements](#collecting-requirements)  
[2.2. Requirements Analysis and Alignment](#requirements-analysis-and-alignment)  
[2.3. Enterprise Infrastructure Assessment](#enterprise-infrastructure-assessment)  
[3. REFERENCES](#references)  
LIST OF TABLES
[Table 1: Key project benefit ](#_Toc215850893)  
[Table 2: Requirement Overview ](#_Toc215850894)  
[Table 3: Requirement analysis and project alignment ](#_Toc215850895)  
LIST OF FIGURES
[Figure 1: PhishLens System Architecture ](#_Toc215850909)  
[Figure 2: Network Infrastructure Prior to PhishLens Implementation ](#_Toc215850910)  
[Figure 3: Network Infrastructure Enhanced with the PhishLens System ](#_Toc215850911)  

# INTRODUCTION
## Purpose of Requirement Document
The Requirement Document serves as a foundational reference that clearly defines all functional and non-functional requirements necessary for the successful implementation of the PhishLens project. Its purpose is to ensure that every team member and stakeholder fully understands the project's objectives, scope, constraints, and strategic direction.
> This document also acts as a verification tool to confirm that the system design aligns with enterprise security needs, technical expectations, and compliance requirements. By outlining detailed requirements for each system component such as the Machine Learning enhanced Mail Gateway, DNS block, and centralized SIEM monitoring it enables consistent development, minimizes ambiguity, and ensures that the project is executed according to schedule.
## Project Overview
> Phishing remains one of the most persistent and effective attack techniques used by cybercriminals to compromise individuals and organizations. Modern phishing campaigns employ advanced social engineering, domain impersonation, URL obfuscation, and rapid infrastructure rotation, making traditional signature and blocklist-based defenses increasingly ineffective. As attackers continuously evolve their methods, organizations require a security architecture capable of detecting not only known threats but also emerging and previously unseen phishing techniques.
>
> The PhishLens system was conceptualized to address these gaps by combining machine learning--driven URL classification, advanced email filtering, DNS-level protection, and centralized threat monitoring. Unlike legacy email security models, PhishLens adopts a defense-in-depth approach:
- Emails are ingested and analyzed at the gateway using Postfix and Rspamd.
- URLs are evaluated through a dedicated Machine Learning engine based on a DistilBERT model.
- Malicious domains are blocked at the DNS layer using pfBlockerNG DNSBL.
- All event logs are collected and correlated within Wazuh to detect multi-stage phishing attempts.
> The system is deployed entirely on-premises within a segmented virtualized infrastructure resembling real-world enterprise environments, using separate WAN, DMZ, LAN, and MGMT networks for isolation and security. This architecture ensures that PhishLens not only addresses technical requirements but also aligns with industry best practices for email security, threat detection, and incident response.
## Current Challenges and Context
> Organizations today face increasingly sophisticated phishing attacks that exploit both technical vulnerabilities and human behavior. Traditional email security solutions---often reliant on static signatures, blocklists, and basic message filtering---are no longer sufficient to detect modern phishing campaigns that evolve rapidly and frequently evade legacy defenses. The challenges that motivated the development of the PhishLens system include the following:
- Evasion of Traditional Signature-Based Detection
> Phishing kits and malicious URLs change frequently, often using dynamically generated domains, randomized URL paths, and obfuscation techniques. Traditional email filters, which rely heavily on known patterns or database lookups, struggle to detect these new or mutated attacks.
- Lack of Behavioral and Predictive Analysis
> Most conventional email gateways lack machine learning capabilities. As a result, they cannot analyze the semantic or contextual features within URLs or message content, making them ineffective against zero-day phishing attempts that do not yet appear in threat intelligence feeds.
- Limited Integration Between Email Filtering and Network-Level Controls
> In many environments, email filtering and DNS enforcement operate as independent systems. Without coordination, a phishing email that bypasses initial filtering may still succeed when a user clicks its embedded link. The absence of integrated controls increases the likelihood of successful compromise.
- Insufficient Visibility Across the Attack Lifecycle
> Security events generated by mail gateways, DNS filters, and firewalls are often scattered across different systems. Without centralized logging and correlation, administrators cannot easily trace or understand multi-stage phishing attempts, such as when a malicious email is delivered, opened, and acted upon.
- Need for Realistic Enterprise Simulation in Academic Context
> Academic projects frequently lack realistic network isolation, making it difficult to demonstrate the challenges faced by real organizations. A segmented architecture resembling enterprise environments (DMZ, LAN, MGMT, WAN) is necessary to accurately model real-world operational and security challenges.
- Increasing User Exposure to Sophisticated Phishing Techniques
> Human error remains a significant factor in security breaches. Even when users receive warnings or filtering is applied, sophisticated phishing messages may still appear legitimate. Without layers beyond the initial email filter, organizations remain vulnerable to user actions, such as clicking harmful URLs.
- Lack of Unified Alerting and Incident Response Mechanisms
> When detection tools operate in isolation, alerts can be delayed, overlooked, or fragmented. Organizations require a unified pipeline that not only detects suspicious events but also delivers real-time alerts for immediate action.

  **Key Benefit**                                              **Description**
  ------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Improved Phishing Detection Accuracy                         The integration of a DistilBERT-based phishing URL classifier significantly enhances detection capabilities beyond traditional signature-based methods, enabling recognition of zero-day and highly obfuscated phishing attempts

  Multi-Layer Security Protection                              Combining ML analysis, Rspamd filtering, DNSBL domain blocking, and SIEM correlation creates a comprehensive defense pipeline that mitigates phishing threats at multiple stages of the attack chain

  Enterprise-Grade Network Segmentation                        The use of a segmented VMware environment (WAN, DMZ, LAN, MGMT) mirrors real enterprise infrastructure, reducing attack surface and improving isolation between services

  Centralized Monitoring and Incident Correlation              Wazuh aggregates logs from all system components, correlating events such as ML detections, DNS blocks, and firewall activity to provide high-visibility incident insights.

  Enhanced Administrative Awareness Through Real-Time Alerts   Automated alerts delivered via Discord or other channels ensure administrators receive immediate notifications of suspicious activity, enabling faster incident response

  Reduced User Exposure to Malicious Content                   Even if phishing emails bypass initial filtering, pfBlockerNG DNSBL prevents users from resolving or accessing malicious domains, significantly lowering compromise risk

  Maintainable and Modular System Architecture                 The separation of components such as Postfix, Rspamd, ML server, pfSense, and Wazuh allows easier updates, independent scaling, and simplified troubleshooting
: Table 1: Key project benefit
|---|
# REQUIREMENTS COLLECTION AND ANALYSIS
## Collecting Requirements
> The requirements for the PhishLens system were gathered through a structured analysis of organizational needs, current phishing threat landscapes, and the practical constraints of on-premise security infrastructures. The focus of this phase was to understand how real-world phishing campaigns operate, how modern enterprises defend against them, and what technical capabilities are necessary to support a multi-layer email security platform.
>
> To ensure completeness and accuracy, requirement collection was conducted using the following inputs:
- Assessment of common phishing attack vectors, including embedded malicious URLs, spoofed sender identities, and domain impersonation patterns frequently observed in real email threats.
- Evaluation of existing open-source security technologies such as Postfix, Rspamd, FastAPI, pfSense, pfBlockerNG, and Wazuh to determine how these tools can be effectively combined to form a cohesive defense pipeline.
- Analysis of operational workflows in enterprise email systems, focusing on message handling, authentication checks, content filtering, DNS enforcement, and centralized monitoring.
- Review of the simulated enterprise network environment, which includes segmented WAN, DMZ, LAN, and MGMT zones, to ensure that requirements fit the architectural boundaries and security expectations.
- Consultation with academic supervisors and project guidelines, aligning the system's objectives with Capstone evaluation standards such as clarity, feasibility, security relevance, and demonstrability.
The collected requirements emphasize security effectiveness, real-world applicability, and system maintainability. They provide a foundation for designing a layered phishing defense mechanism that can detect, mitigate, and report phishing attempts across multiple stages of the email delivery and user interaction lifecycle.

  **No.**   **Requirement**
  --------- ---------------------------------------------------------------
  1         Multi-layer Email Security Pipeline

  2         Machine Learning--Driven Phishing Detection

  3         Integration with Rspamd Analysis Engine

  4         Enterprise-Style Segmented Network Architecture

  5         DNSBL-Based Domain Blocking

  6         Centralized Log Collection and Threat Correlation

  7         Real-Time Alerting and Incident Visibility

  8         Reliable Email Delivery to Internal IMAP Server
: Table 2: Requirement Overview
|---|
## Requirements Analysis and Alignment

  **Requirement**                                     **Description**
  --------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Multi-layer Email Security Pipeline                 The system must implement a layered defense model combining email filtering, machine learning analysis, DNS-based blocking, and SIEM correlation to detect and mitigate phishing attacks across multiple stages.

  Machine Learning--Driven Phishing Detection         The system must evaluate URLs embedded in inbound emails using a pretrained DistilBERT phishing-detection model, enabling recognition of novel or previously unseen phishing URLs.

  Integration with Rspamd Analysis Engine             The system must integrate ML output into Rspamd's scoring pipeline to influence message disposition (reject, quarantine, or accept) based on combined heuristic, authentication, and ML signals

  Enterprise-Style Segmented Network Architecture     The system must operate within a virtualized environment segmented into WAN, DMZ, LAN, and MGMT zones to simulate realistic enterprise isolation and reduce attack surface.

  DNSBL-Based Domain Blocking                         The system must prevent users from resolving or visiting known malicious domains by enforcing DNS-based filtering through pfBlockerNG DNSBL on pfSense

  Centralized Log Collection and Threat Correlation   The system must forward logs from Postfix, Rspamd, pfSense, DNSBL, and the ML API to Wazuh for centralized monitoring, correlation, and incident detection

  Real-Time Alerting and Incident Visibility          The system must generate alerts for critical events (phishing detection, DNS blocks, authentication failures) and forward these alerts to administrators through configured communication channels (e.g., Discord)

  Reliable Email Delivery to Internal IMAP Server     The system must deliver validated and accepted emails to the internal Dovecot IMAP server using LMTP, ensuring secure transport between network zones.

  : **Table 3:** Requirement analysis and project alignment

## Enterprise Infrastructure Assessment

A)  **Network Infrastructure of the PhishLens System**

![**Figure 1:** PhishLens System Architecture](../03_So-do-he-thong/system-architecture-overview.png)

B)  **Enterprise network infrastructure**

![**Figure 2:** Network Infrastructure Prior to PhishLens Implementation](../03_So-do-he-thong/architecture-without-phishlens.png)

C)  **Enterprise network infrastructure with PhishLens implementation**

![**Figure 3:** Network Infrastructure Enhanced with the PhishLens System](../03_So-do-he-thong/architecture-without-phishlens.png)

# REFERENCES

Rendall, K., Nisioti, A., & Mylonas, A. (2020). *Towards a multilayered phishing detection*. Sensors, 20(16), 4540, from <https://doi.org/10.3390/s20164540>

Kapan, S. (2023). *Improved Phishing Attack Detection with Machine Learning*. Applied Sciences, 13(24), Article 13269, from <https://www.mdpi.com/2076-3417/13/24/13269>

Lomas, A. (2014). *Implementation and use of DNS RPZ in malware and phishing defence* \[White paper\]. SANS Institute, from <https://www.sans.org/white-papers/34535/>

Kavya, S., & Sumathi, D. (2025). *Staying ahead of phishers: A review of recent advances and emerging methodologies in phishing detection*. Artificial Intelligence Review, 58, Article 50, from <https://doi.org/10.1007/s10462-024-11055-z>
