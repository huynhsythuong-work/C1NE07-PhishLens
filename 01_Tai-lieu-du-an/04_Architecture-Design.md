![](../assets/Architecture Design Document_img001.png)

---

International School

CAPSTONE PROJECT 1

CMU-CS 450

Architecture Design Document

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

MSc Thach, Ban Tran                15/12/2025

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
| 1.0 | September 29th, 2025 | Initial Release | All members | x |
| 2.0 | December 15th, 2025 | Official Document | All members | x |

**TABLE OF CONTENTS**

[1. INTRODUCTION](#introduction)

[1.1. Project Overview](#project-overview)

[1.2. Purpose](#purpose)

[2. ARCHITECTURE](#architecture)

[2.1 Hardware Component Description](#hardware-component-description)

[2.2 PhishLens Architecture Overview](#_Toc215837949)

[2.3 PhishLens Components](#phishlens-components)

[**2.3.1 Mail Gateway [16](#mail-gateway)**](#mail-gateway)

[**2.3.2 Machine Learning Service [18](#machine-learning-service)**](#machine-learning-service)

[**2.3.3 DNS Filtering Layer [19](#dns-filtering-layer)**](#dns-filtering-layer)

[**2.3.4 Security Information and Event Management Server [20](#security-information-and-event-management-server)**](#security-information-and-event-management-server)

[**2.3.5 Client Machines [21](#client-machines)**](#client-machines)

[**2.3.6 External Threat and Mail Simulation Server [22](#external-threat-and-mail-simulation-server)**](#external-threat-and-mail-simulation-server)

[2.4 Policy Configuration](#_Toc215837957)

[**2.4.1 Email Scoring and Quarantine Policy [23](#email-scoring-and-quarantine-policy)**](#email-scoring-and-quarantine-policy)

[**2.4.2 Machine Learning Confidence Policy [24](#machine-learning-confidence-policy)**](#machine-learning-confidence-policy)

[**2.4.3 DNS Blocking Configuration [25](#dns-blocking-configuration)**](#dns-blocking-configuration)

[**2.4.4 Alert Severity and Incident Notification Policy [27](#alert-severity-and-incident-notification-policy)**](#alert-severity-and-incident-notification-policy)

[**2.4.5 System Performance and Timeout Policy [28](#section-1)**](#section-1)

[3. CONCLUSION](#conclusion)

[4. REFERENCES](#references)

**\**

**LIST OF TABLE****S**

[**Table 1:** Components Detailed Description ](#_Toc207065908)

[**Table 2:** Email Scoring Levels and Actions ](#_Toc207065909)

[**Table 3:** Machine Learning Confidence Thresholds ](#_Toc207065910)

[**Table 4:** DNS Block Categories ](#_Toc207065910)

[**Table 5:** Alert Severity Levels ](#_Toc207065910)

**LIST OF FIGURES**

[**Figures 1:** Phishing system hardware ](#_Toc207065908)

[**Figures 2:** PhishLens Architecture Components Diagram ](#_Toc207065909)

# INTRODUCTION

## 1.1. Project Overview

Phishing has rapidly evolved into one of the most significant cybersecurity threats targeting modern organizations. Traditional email filtering mechanisms, such as static rule-based systems or signature-based spam detection, are no longer sufficient to counter sophisticated phishing techniques. Attackers increasingly utilize short-lived domains, HTML obfuscation, brand impersonation, dynamically generated URLs, and encrypted phishing pages, making detection extremely challenging in enterprise environments.

PhishLens is an enterprise security system designed to identify and prevent phishing attacks through a structured multi layer architecture. Modern phishing techniques often evade traditional filters, so the system focuses on deeper inspection of email content, analysis of embedded links, and detection of unusual behavior patterns.

The design brings together several key capabilities: a Mail Gateway that analyzes messages in real time, a Machine Learning service that evaluates suspicious links and related textual content, a DNS control layer that blocks access to known malicious domains, and a centralized monitoring platform that correlates security events across the entire environment.

## 1.2. Purpose

The purpose of this document is to present a clear and structured description of the PhishLens system architecture. It explains how the main components are organized, how they interact, and why each design choice is important for reliable protection against phishing attacks.

This document serves as a reference for understanding the overall structure of the system, including the Mail Gateway, the Machine Learning service, the DNS control layer, and the centralized monitoring platform. It outlines the functions of each part of the system and defines the principles that guide communication, data flow, and security operations.

By providing a detailed view of the architecture, this document supports implementation, maintenance, and future development. It ensures that anyone working with the system can understand its design, operate it correctly, and extend it when new requirements or threats emerge.

# ARCHITECTURE

## **2.1 Hardware Component Description**

The PhishLens system is deployed within a fully virtualized enterprise-like environment built on VMware. The physical and virtual hardware components are organized into security zones that mirror a real corporate infrastructure. This segmentation enables accurate simulation of email flows, phishing attempts, DNS queries, and log correlation across the system.

***Figure 1:** Phishing system hardware*

![Drawing1](../assets/Architecture Design Document_img002.jpeg)

**Main Components of the Architecture**

**1. Virtualization Platform**

The entire system is built on a virtualization platform that acts as the foundation for the security environment.\
Its functions include:

- Providing virtual machines for all system components

- Allowing controlled segmentation of the network into distinct zones

- Supporting snapshots, rollbacks, and safe testing of attack scenarios

- Ensuring resource isolation so that the behavior of one component does not affect others

Through virtualization, the architecture can simulate real enterprise workloads while maintaining complete control and repeatability during testing.

**2. pfSense Firewall and Network Gateway**

The pfSense server is the central point of traffic control inside the environment. It segments the virtual network into four primary zones that represent the structure of a real organization:

- External network zone

- Demilitarized zone

- Internal user zone

- Management zone

Its key responsibilities include:

**Traffic Filtering and Routing**

pfSense inspects all incoming and outgoing packets, ensures that only required services are exposed to the external network, and enforces strict communication rules between zones.

**DNS Resolver Function**

The firewall hosts the DNS Resolver that processes all DNS queries from the internal network. This resolver plays a central role in blocking access to malicious domains.

**List-Based Protection with DNSBL**

pfSense uses pfBlockerNG with DNSBL feeds to block known phishing and malware domains at the DNS layer. These lists are updated regularly from curated external intelligence sources.

**Logging and Forwarding**

Network traffic events are logged locally on pfSense and can be forwarded to the Wazuh server. Integration with Wazuh is planned and will be expanded with correlation rules in later stages.

pfSense forms the foundation of the network defense by ensuring that traffic flows are predictable and that malicious connections are blocked before reaching internal clients.

**3. Mail Gateway Server**

The Mail Gateway is designed to communicate with the Machine Learning server through a dedicated script. Integration is under development, and extracted URLs or text content will be forwarded for prediction once enabled.

**Postfix Message Transfer System**

- Accepts incoming mail sessions

- Routes email to internal delivery systems

- Provides the first entry point for attack traffic

**Rspamd Content Analysis Engine**

Rspamd performs advanced inspection of message content, including:

- Header validation

- URL extraction

- HTML analysis

- Reputation checks

- Structural anomaly detection

This analysis produces an initial classification score that determines whether further inspection is required.

**Integration with Machine Learning**

The Mail Gateway is designed to communicate with the Machine Learning server through a dedicated script that sends extracted URLs or text content to the Machine Learning server for prediction. The result will influence the final score and classification of the message once integration is fully enabled.

**Policy Enforcement**

Based on the final score, the gateway can:

- Deliver the message

- Move it to a spam folder

- Quarantine it for review

- Reject it outright

This component is the primary shield against phishing attempts entering the organization.

**4. Machine Learning Server**

The Machine Learning server provides an intelligent evaluation mechanism that improves detection accuracy beyond traditional techniques.

**FastAPI Prediction Interface**

The server runs a prediction service that:

- Accepts textual inputs such as URLs or extracted email content for prediction.

- Applies preprocessing steps

- Passes data to the trained model

- Returns a probability score that expresses the likelihood of phishing behavior

**Model Execution Engine**

The model uses a BERT-base architecture fine-tuned for phishing detection. It is kept in memory by the FastAPI service to ensure efficient and consistent prediction performance.

**Logging and Monitoring**

The server records useful metadata about predictions, including:

- The server records basic metadata about predictions

- These logs support operational monitoring and can be used later to evaluate and improve the model.

This information supports model tuning, future retraining, and system evaluation.

The Machine Learning server adds an adaptive and analytical layer that strengthens the security posture of the entire architecture.

**5. Wazuh Security Information and Event Management Server**

The Wazuh server provides complete visibility into the behavior of the system. It forms the analytical and investigative backbone of the architecture.

**Log Aggregation**

It collects logs from:

- The Mail Gateway

- The firewall

- The DNS Resolver

- Internal clients

- The Machine Learning server

**Correlation Engine**

The server examines events across different components and identifies patterns that indicate phishing activity. For example:

- A suspicious email arrives

- A user clicks a link

- The DNS Resolver blocks the domain

- The firewall denies related traffic

These connections will enable construction of a threat timeline once full correlation rules are in place.\
**Alert Generation**

When suspicious behavior is detected:

- Alerts can be sent to administrators

- Dashboards display active threats

- Incident data is stored for later review

**Compliance and Reporting**

The SIEM supports audit requirements by retaining historical logs and enabling long term analysis of system behavior.

Without this server, administrators would lack insight into how phishing attacks propagate and how effective each defensive layer is.

**6. Internal Client Machines**

Client machines represent the users of the organization. They receive email from the Mail Gateway and generate activity that triggers various security systems.

**Role in the Architecture**

- Validate whether email classification is correct

- Simulate real user behavior such as clicking unknown links

- Produce DNS queries and local logs

- Allow testing of incident response procedures

These machines help demonstrate how phishing attempts must be addressed in a realistic environment.

**7. External Mail and Threat Simulation Server**

This server acts as the outside world. It is used to evaluate how the system behaves under controlled phishing conditions.

**Key Uses**

- Sending legitimate messages

- Sending crafted phishing emails

- Testing detection accuracy

- Stress testing the system

It ensures that the architecture is validated under realistic attack scenarios.

**2.2 PhishLens Architecture Overview**

***Figure 2:** PhishLens Architecture Components Diagram*

![](../assets/Architecture Design Document_img003.png)

The PhishLens system is designed as a multi-layer architecture that integrates Machine Learning, email filtering, DNS-based threat blocking, and centralized monitoring into a cohesive on-premises security platform. The architecture follows a defense-in-depth model, ensuring that phishing attacks are detected, blocked, and logged at multiple stages of a typical enterprise communication workflow.

The system is divided into four primary layers:

**1. Mail Gateway Layer**

The Mail Gateway is the first point where incoming messages from the external network are received. It performs intensive inspection of email content before the message can reach internal users.

This layer provides:

- Deep inspection of message headers and content

- Extraction of URLs and HTML fragments for analysis

- Evaluation of message authenticity using SPF, DKIM, and DMARC

- Security scoring through rule based analysis

- Communication with the Machine Learning service for advanced classification

- Enforcement of policies such as delivery, quarantine, or rejection

By placing this component in the demilitarized zone, the organization ensures that potential threats are evaluated before they enter the internal network.

**2. Machine Learning Analysis Layer**

This layer provides intelligence that enhances the detection capability of the Mail Gateway. Instead of depending only on static rules, the system uses computational models to examine link structure, content patterns, and other indicators that suggest phishing behavior.

Capabilities include:

- Real time prediction based on textual inputs

- Processing of textual inputs such as URLs or extracted email text

- Use of a BERT-base phishing detection model fine-tuned on email/URL data for efficient computation

- Return of a probability value that influences the final score

- Logging of prediction results for operational review

This layer allows the system to detect threats even when the attacker uses new or unseen techniques.

**3. DNS Filtering and Control Layer**

Once a message reaches a user, phishing attempts often rely on the user clicking a malicious link. The DNS filtering layer is designed to stop this action by blocking access to known malicious or suspicious destinations.

This layer includes:

- A DNS Resolver that handles all requests from internal clients

- Application of DNSBL-based blocking to prevent resolution of dangerous domains

- Use of curated threat intelligence lists for accurate blocking

- Recording of blocked queries and the ability to forward them to the security information server

This containment measure ensures that even if a user interacts with a phishing message, the attempt cannot progress further.

**4. Centralized Monitoring and Analytics Layer**

The security information and event management layer provides visibility across the entire architecture. It collects and correlates events from all layers and presents them to administrators in a unified manner.

Functions include:

- Aggregation of logs from the Mail Gateway, firewall, DNS Resolver, and client machines

- Identification of sequences such as message delivery, user interaction, and DNS blocking

- Generation of alerts for suspicious behavior

- Visual dashboards for threat tracking

- Long term storage for investigation and compliance

This layer transforms raw events into actionable insight and allows administrators to understand the complete path of a phishing attempt from entry to containment.

**5. Network Segmentation and Communication Flow**

The architecture uses strict segmentation to ensure secure and predictable communication:

- The external network interacts only with the Mail Gateway

- The Machine Learning server communicates only with the Mail Gateway

- Internal users send DNS requests exclusively to the DNS Resolver

- All servers are designed to forward logs to the security information server

- The firewall controls every flow between zones

This structure reduces attack surface, prevents lateral movement, and simplifies monitoring.

**6. Integration of Layers into a Complete Protection System**

Although each layer performs a distinct role, they operate as a unified system:

- The Machine Learning layer enhances accuracy by classifying suspicious URLs or text that may appear benign to rule-based filters

- The DNS layer blocks dangerous destinations if a message bypasses earlier defenses

- The centralized monitoring layer is intended to correlate these events and present a complete threat timeline as correlation rules are developed.

- The Mail Gateway blocks suspicious messages at the perimeter

This combination creates a strong and balanced defense structure capable of addressing both known and emerging phishing attacks.

## **2.3 PhishLens Components**

The PhishLens system is composed of several integrated components that work together to detect, block, and monitor phishing activities across multiple layers. Each component fulfills a specific role within the phishing detection pipeline, and the interactions between them ensure complete coverage from email entry to DNS resolution and event correlation.

The high-level component groups include:

- Mail Gateway (Postfix + Rspamd + Lua integration)

- Machine Learning Analysis Service (FastAPI + BERT-base phishing model)

- DNS Filtering Layer (pfSense + pfBlockerNG DNSBL)

- Wazuh SIEM for monitoring and alerts

- VMware-based network environment with segmented zones

The detailed descriptions of each component are provided in the following sections.

***Table 1:** Components Detailed Description*

| Component | Role | Responsibilities |
|---|---|---|
| -------------- Mail Gateway -------------- -------------- -- -- | -------------------------------------- Email filtering and threat detection -------------------------------------- -------------------------------------- -- -- | -------------------------------------------------------------------------------------------------------------------------------------------------------- Receives inbound emails, validates SPF/DKIM/DMARC, extracts URLs, communicates with ML API, scores messages, classifies phishing, sends logs to Wazuh. -------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------- -- -- |
| --------------- Lua ML Plugin --------------- --------------- -- -- | --------------------------------------- Feature extraction and ML integration --------------------------------------- --------------------------------------- -- -- | ---------------------------------------------------------------------------------------------------------------------------------------------------- Parses email content, extracts URLs or textual content, sends JSON payload to ML API, receives prediction results, updates Rspamd scoring symbols. ---------------------------------------------------------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------- -- -- |
| -------------------------- Machine Learning Service -------------------------- -------------------------- -- -- | ----------------------------------- Real time phishing classification ----------------------------------- ----------------------------------- -- -- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ Accepts textual input from the Mail Gateway, logs basic inference data that can be used later for tuning using the PyTorch runtime, returns phishing probability scores, logs inference data for monitoring and tuning ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ -- -- |
| ------------------ pfSense Firewall ------------------ ------------------ -- -- | ----------------------------------------------- Network segmentation and security enforcement ----------------------------------------------- ----------------------------------------------- -- -- | ----------------------------------------------------------------------------------------------------------------- Separates WAN/DMZ/LAN/MGMT, forwards traffic, enforces firewall rules, logs network events, hosts DNS Resolver. ----------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------- -- -- |
| ------------- pfBlockerNG ------------- ------------- -- -- | --------------------------- DNS-based domain blocking --------------------------- --------------------------- -- -- | --------------------------------------------------------------------------------------------------- Blocks known phishing and malware domains using configured DNSBL feeds and logs DNS block events. --------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------- -- -- |
| -------------- DNS Resolver -------------- -------------- -- -- | ---------------------- DNS query processing ---------------------- ---------------------- -- -- | ---------------------------------------------------------------------------------------------------------------------------------------------- Resolves internal DNS queries, enforces DNSBL decisions from pfBlockerNG, and can report DNS events to Wazuh when log forwarding is enabled. ---------------------------------------------------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------- -- -- |
| ------------ Wazuh SIEM ------------ ------------ -- -- | --------------------------------------- Log aggregation and event correlation --------------------------------------- --------------------------------------- -- -- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ Collects logs from the Mail Gateway, pfSense, DNS, and operating systems; correlates phishing-related events; and provides alerting capabilities that can be configured to notify administrators via email or Discord. ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ -- -- |
| ----------------- Client Machines ----------------- ----------------- -- -- | --------------------- End-user simulation --------------------- --------------------- -- -- | ------------------------------------------------------------------------------------- Receives emails, clicks URLs, triggers DNS requests, generates events for analysis. ------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------- -- -- |
| --------------------------- External Mail/Test Source --------------------------- --------------------------- -- -- | -------------------- Simulated attacker -------------------- -------------------- -- -- | Sends phishing emails, tests ML and DNS systems, validates pipeline performance. |
### **2.3.1 Mail Gateway**

The Mail Gateway is the central inspection point for all inbound messages. Its purpose is to identify and contain malicious content before it reaches internal users. It sits in the demilitarized zone to ensure that untrusted traffic does not directly enter the internal network.

**Postfix Core Functionality**

Postfix receives inbound sessions from external mail sources. It manages:

- Establishment of the mail transaction

- Validation of allowed recipients

- Transfer of messages for scanning

- Delivery of processed content to internal clients

Postfix serves as the backbone of message routing and ensures that every message is passed through required security stages.

**Rspamd Advanced Content Analyzer**

Rspamd conducts a comprehensive review of each message. Its functions include:

- Analysis of sender reputation

- Examination of header fields and inconsistencies

- Structural evaluation of the message body

- Extraction of embedded URLs and script fragments

- Triggering rule based detection mechanisms

Rspamd produces an initial security score that indicates the level of risk associated with the message.

**Feature Extraction and Machine Learning Integration**

A dedicated script extracts URLs or textual elements from emails and forwards them to the Machine Learning service for classification. HTML structural analysis is not used in the current implementation.

**Final Decision Workflow**

The Mail Gateway uses combined results from rules, Machine Learning predictions, and policy settings to determine the final action:

- Deliver

- Reject

- Quarantine

- Mark as suspicious

This workflow is designed to minimize false positives while maintaining strong protection.

### **2.3.2 Machine Learning Service**

The Machine Learning service provides adaptive intelligence capable of detecting patterns that traditional filters often miss. This component significantly increases the system\'s ability to identify new phishing tactics.

**Prediction Interface and API Controller**

The service operates through a FastAPI application that:

- Validates incoming feature requests

- Applies preprocessing steps

- Interacts with the prediction model

- Returns a probability score that expresses the likelihood of phishing behavior

This interface ensures consistent communication between the Mail Gateway and the Machine Learning engine.

**Model Execution and Computation Engine**

The model is implemented using the BERT-base architecture from HuggingFace and executed through the PyTorch framework, which provides efficient inference for real time classification. The Machine Learning engine:

- Loads the model into memory

- Processes tokenized textual inputs

- Generates probability values

- Maintains stable performance under load

**Monitoring, Logging, and Analytical Insight**

The Machine Learning server records:

- Prediction results

- Processing time

- Unusual patterns that may indicate new phishing trends

These records help refine detection accuracy over time.

### **2.3.3 DNS Filtering Layer**

The DNS filtering layer serves as a strong containment measure that provides protection even when phishing messages bypass email inspection. It prevents internal users from reaching malicious infrastructure controlled by attackers.

**DNS Resolver Core Function**

The Resolver installed on the firewall performs:

- Handling of all client requests for name resolution

- Forwarding of allowed requests to external name servers

- Logging of every query for forensic analysis

In this project, the DNS filtering layer is implemented using pfBlockerNG on pfSense, using DNSBL feeds to enforce domain-based blocking.

**DNSBL Based Domain Control System**

The DNSBL mechanism in pfBlockerNG provides domain-level protection by returning blocked responses for specific domains. It can:

- Block known phishing domains by returning empty or invalid responses

- Optionally redirect requests to a safe landing page for analysis

- Record blocked attempts for evaluation and troubleshooting

**Threat Intelligence Integration and Update Workflow**

The DNS layer relies on curated lists from trusted sources. It periodically updates these lists to maintain coverage over new threats.

**DNS Query Logging and Correlation**

DNS queries and blocking events are logged and can be forwarded to the SIEM. This enables correlation between user actions and earlier message events.

### **2.3.4 Security Information and Event Management Server**

The Wazuh server provides complete visibility across all system components. It analyzes data, identifies patterns, and assists administrators in understanding the flow of attack activity.

**Distributed Log Collection System**

The SIEM collects logs from:

- The Mail Gateway

- The firewall

- The DNS Resolver

- The Machine Learning server

- Client machines

This centralization allows unified correlation of events.

**Behavior Correlation and Attack Timeline Reconstruction**

Wazuh identifies connections such as:

- A suspicious email entering the system

- A user clicking its link

- A blocked DNS request triggered by that action

This sequence provides a clear picture of how far the attack progressed.

**Alert Generation, Visualization, and Incident Support**

The SIEM:

- Sends alerts based on severity

- Displays dashboards for real time threat monitoring

- Supports audit procedures through long term log storage

Through this server, administrators gain insight into both individual incidents and long term threat trends.

### **2.3.5 Client Machines**

Client machines simulate real users and show how phishing attempts behave in a practical environment.

**User Interaction Simulation**

Clients:

- Receive email

- Open and read messages

- Click on suspicious links

- Generate DNS and system activity

**Log and Behavior Contribution**

The behavior of client machines contributes valuable context to the SIEM, helping identify:

- Likely victims

- Repeated user errors

- Exposure paths inside the network

They are essential for realistic system evaluation.

### **2.3.6 External Threat and Mail Simulation Server**

This server operates outside the protected zones and simulates the behavior of real attackers.

**Attack Generation**

It sends:

- Benign email for baseline measurement

- Targeted phishing messages

- Messages with obfuscated or malicious scripts

**Stress Testing and Evaluation**

It helps test:

- Load tolerance of the Mail Gateway

- Performance of the Machine Learning service

- Reliability of DNS filtering

- Accuracy of correlation across layers

This component validates the real world readiness of the system.

**2.4 Policy Configuration**

The PhishLens system uses a structured set of policies to ensure consistent detection, reliable message handling, transparent decision making, and accurate protection against phishing attempts. These policies govern how messages are scored, how predictions from the Machine Learning service are interpreted, how domain blocking is enforced at the DNS layer, and how alerts are generated in the security information platform.

The purpose of these policies is to create predictable behavior across all components, reduce errors, and maintain an effective balance between security and usability. Each policy described below is critical for the stability and reliability of the overall architecture.

### **2.4.1 Email Scoring and Quarantine Policy**

Every message that enters the Mail Gateway is evaluated through a combination of rule based inspection and Machine Learning assessment. The final score determines the action that the system takes.

The score reflects:

- Structural anomalies in the message

- Suspicious content patterns

- Results from authentication checks

- Machine Learning probability

- Rule based indicators

***Table 2**: Email Scoring Levels and Actions*

| ----------------- Score Range ----------------- ----------------- -- -- | -------------------- Classification -------------------- -------------------- -- -- | Action |
|---|---|---|
| -------- 0 to 5 -------- -------- -- -- | ------------------- Clean or low risk ------------------- ------------------- -- -- | --------------------------- Deliver to the user inbox --------------------------- --------------------------- -- -- |
| --------- 5 to 15 --------- --------- -- -- | -------------------- Suspicious content -------------------- -------------------- -- -- | ------------------------------------------------- Deliver with warning or move to the spam folder ------------------------------------------------- ------------------------------------------------- -- -- |
| ---------- Above 15 ---------- ---------- -- -- | --------------------------- High phishing probability --------------------------- --------------------------- -- -- | Quarantine or reject the message and notify administrators |
This policy ensures that potentially dangerous messages are contained while minimizing false positives that may disrupt normal communication.

Additional rules include:

- Messages from trusted internal sources can follow relaxed scoring thresholds

- Messages containing executable attachments or script tags may receive higher default scores

- Scoring tables can be tuned based on false positive analysis and feedback from the security team

### **2.4.2 Machine Learning Confidence Policy**

The Machine Learning service returns a probability value representing the likelihood that a message contains phishing content. This value is mapped into scoring categories to ensure fair and consistent interpretation.

***Table 3:** Machine Learning Confidence Thresholds*

| ----------------------- Probability Value ----------------------- ----------------------- -- -- | -------------------- Interpretation -------------------- -------------------- -- -- | ---------------------- Score Adjustment ---------------------- ---------------------- -- -- |
|---|---|---|
| ----------- Below 0.4 ----------- ----------- -- -- | ----------------------- Likely benign content ----------------------- ----------------------- -- -- | ---------------- No score added ---------------- ---------------- -- -- |
| ---------- 0.4--0.7 ---------- ---------- -- -- | ------------------- Uncertain content ------------------- ------------------- -- -- | ---------------------- Moderate score added ---------------------- ---------------------- -- -- |
| ---------- 0.7--0.9 ---------- ---------- -- -- | ----------------------------- Suspicious pattern detected ----------------------------- ----------------------------- -- -- | ------------------------- Significant score added ------------------------- ------------------------- -- -- |
| ------ ≥0.9 ------ ------ -- -- | --------------------------- Strong phishing signature --------------------------- --------------------------- -- -- | Maximum score added |
In the intended implementation, scores above 0.9 will trigger a high severity symbol in Rspamd and significantly increase the final message score.

The following policies also apply:

- If the Machine Learning server is unreachable, the message receives a default uncertain score

- Predictions are logged for future tuning and model improvement

- Frequently appearing URLs are cached to reduce repeated requests

- Thresholds may be adjusted to match organizational risk tolerance

This policy allows the intelligent layer of the system to integrate smoothly with traditional detection processes.

### **2.4.3 DNS** Blocking Configuration

The DNS filtering layer is responsible for preventing user access to malicious domains. This component remains active even when earlier layers fail to identify a threat.\
The system uses pfBlockerNG DNSBL to override DNS answers for domains that are considered unsafe.

***Table 4:** DNS Block Categories*

| -------------- Category -------------- -------------- -- -- | ----------------- Description ----------------- ----------------- -- -- | ------------ Action ------------ ------------ -- -- |
|---|---|---|
| --------------------------- Verified phishing domains --------------------------- --------------------------- -- -- | ----------------------------------------------- Listed in trusted external intelligence feeds ----------------------------------------------- ----------------------------------------------- -- -- | ------------------------------------------------- Block by returning an empty or invalid response ------------------------------------------------- ------------------------------------------------- -- -- |
| ------------------------------ Malware distribution domains ------------------------------ ------------------------------ -- -- | -------------------------------------------------- Known to host dangerous files or control servers -------------------------------------------------- -------------------------------------------------- -- -- | ----------------------------------- Block or redirect for containment ----------------------------------- ----------------------------------- -- -- |
| ---------------------------- Internal deny list domains ---------------------------- ---------------------------- -- -- | --------------------------------------- Manually identified by administrators --------------------------------------- --------------------------------------- -- -- | --------------------------------------- Mandatory block with alert generation --------------------------------------- --------------------------------------- -- -- |
| ---------------------------------------- Suspicious or newly registered domains ---------------------------------------- ---------------------------------------- -- -- | --------------------------------------------------------- Monitored based on short domain age or abnormal pattern --------------------------------------------------------- --------------------------------------------------------- -- -- | Controlled response based on policy rules |
These categories are enforced through pfBlockerNG DNSBL rules on the pfSense resolver.

Additional DNS policy rules include:

- Domain lists are refreshed at regular intervals to ensure accuracy

- Any request to a blocked domain is logged and can be forwarded to the security information server.

- Excessive requests from a single client may trigger a high severity alert

- Administrators may manually add or remove entries through the management interface

This layer ensures that even successful phishing attempts cannot progress into credential theft or malware execution.

### **2.4.4 Alert Severity and Incident Notification Policy**

The security information server categorizes alerts based on severity, allowing administrators to focus on the most important threats first. This ensures an effective incident response workflow.

***\***

***Table 5:** Alert Severity Levels*

| -------------------- Severity Level -------------------- -------------------- -- -- | ----------------- Description ----------------- ----------------- -- -- | ------------------- Example Event ------------------- ------------------- -- -- |
|---|---|---|
| Low | --------------------------------------- Informational or minor irregularities --------------------------------------- --------------------------------------- -- -- | ---------------------------------------- Messages with slightly elevated scores ---------------------------------------- ---------------------------------------- -- -- |
| Medium | -------------------------------------- Suspicious activity requiring review -------------------------------------- -------------------------------------- -- -- | ------------------------------------------- Machine Learning score in uncertain range ------------------------------------------- ------------------------------------------- -- -- |
| High | ----------------------------- Confirmed phishing behavior ----------------------------- ----------------------------- -- -- | ------------------------------------------- User attempted to access a blocked domain ------------------------------------------- ------------------------------------------- -- -- |
| Critical | ------------------------------ Active or progressing threat ------------------------------ ------------------------------ -- -- | Multiple clients accessing malicious domains or rapid increase in suspicious messages |
Notification policies:

- High and critical alerts can be configured to be sent immediately to administrators.

- Medium alerts can be grouped for periodic review when alert workflows are configured.

- Low alerts can be retained for later analysis and long-term visibility.

The alerting functionality ensures early detection of new threats and provides clear guidance during investigation.

###  ****

### **2.4.5 System Performance and Timeout Policy**

Because the Mail Gateway requires real time evaluation, performance policies define acceptable processing times and fallback actions.

**Response Time Requirements**

- Machine Learning prediction is designed to complete within approximately two hundred milliseconds under normal load conditions.

- DNS resolution should complete within normal network thresholds

- Message inspection time must remain within acceptable limits to avoid delivery delays

**Fallback Mechanisms**

- If a service exceeds the timeout threshold:

- The Mail Gateway marks the message as uncertain

- Policies treat the message with caution without rejecting it entirely

- Alerts can be generated for repeated timeouts once alerting rules are configured.

**Caching and Optimization**

- To reduce load and improve performance:

- Repeated URLs are cached for quick lookup

- Logging levels are adjusted to avoid unnecessary overhead

- The Machine Learning model remains loaded in memory for fast evaluation

These controls ensure that the system maintains consistent performance even during peak loads.

# **CONCLUSION**

The architecture of the PhishLens system represents a complete and realistic approach to defending enterprise environments against phishing attacks. Instead of relying on a single point of protection, the system is intentionally designed as a multi layer defense structure in which every component contributes to the overall security posture.

The Mail Gateway provides the first inspection point where suspicious content can be identified before it enters the internal network. The Machine Learning service adds analytical depth by classifying URLs and textual elements that may not be detected reliably by traditional rule-based methods. The DNS filtering layer strengthens containment by blocking user access to dangerous domains, even in situations where a message passes earlier stages of detection. The security information and event management layer provides a centralized location for log collection and can be expanded to deliver full visibility into system activity as correlation rules are developed.

PhishLens brings together these layers in a coordinated multi-layer design, enabling consistent detection and controlled isolation, with event correlation capabilities that can be extended in future phases. The architecture is designed to operate entirely inside the enterprise environment, giving organizations complete control of their data and allowing the system to be adapted or expanded as new threats emerge.

Overall, PhishLens demonstrates a strong and practical security design. It reflects the principles of modern security engineering and provides a solid foundation for ongoing improvement, operational readiness, and long term resilience against increasingly sophisticated phishing techniques.

# **REFERENCES**

Sahingoz, O. K., Buber, E., Demir, O., & Diri, B. (2019). Machine learning based phishing detection from URLs. Retrieved November 10, 2025, from\
<https://www.sciencedirect.com/science/article/pii/S0957417418306067>

Verma, R., & Dyer, B. (2015). On the character of phishing URLs: Lexical analysis and detection. Retrieved November 10, 2025, from\
https://ieeexplore.ieee.org/document/7371435

Wazuh. (2022). Detecting malware delivered by phishing emails. Retrieved November 10, 2025, from\
[https://wazuh.com/blog/strrat-detection-with-wazuh/](https://wazuh.com/blog/strrat-detection-with-wazuh/?utm_source=chatgpt.com)

Cục An toàn thông tin -- Bộ Thông tin và Truyền thông. (2022). Nhận biết thư điện tử và tin nhắn lừa đảo. Retrieved November 10, 2025, from\
[https://portal.vinhlong.gov.vn/portal/wpstttt/stttt/page/xemtin.cpx?item=62df4267e324da49e7c90768](https://portal.vinhlong.gov.vn/portal/wpstttt/stttt/page/xemtin.cpx?item=62df4267e324da49e7c90768&utm_source=chatgpt.com)
