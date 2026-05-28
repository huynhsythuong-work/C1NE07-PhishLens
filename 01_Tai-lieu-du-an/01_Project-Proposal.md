![](../assets/Project Proposal Document_img001.png)

---

International School

CAPSTONE PROJECT 1

CMU-CS 450

Project Proposal Document

Version 2.0

Date: December 15th, 2025

Machine Learning-Enhanced Multi-Layer Phishing Detection System

Submitted by

C1NE.07

Thuong, Huynh Sy

Minh, Nguyen Quang

Quyen, Nguyen Tu

Approved by

MSc Thach, Tran Ban

Proposal Review Panel Representative:

Name Signature                     Date

Capstone Project 1 - Mentor:

Name Signature                              Date

MSc Thach, Ban Tran

---

**PROJECT INFORMATION**

| Field | Details |
|-------|--------|
| Project Acronym | PhishLens |
| Start Date | 18 -- August -- 2025 |
| End Date | 15 -- December -- 2025 |
| Scrum master / Project Leader & contact details | Thuong, Huynh Sy Email: huynhsithuong1905@gmail.com Tel: +84 703 385 474 ID: 28219005533 |
| Team members | Name |
| Email | Tel |
| Minh, Nguyen Quang | minhkpka20016@gmail.com |
| 28201205213 | Quyen, Nguyen Tu |
| tuquyen9404@gmail.com | +84 832 180 083 |
| Thuong, Huynh Sy | Signature |
| Signature | Date |
| [REVISION HISTORY]{.smallcaps} | Version |
| Date | Comments |
| Author | Approval |
| August 24th, 2025 | Initial Release |
| All members | x |
| December 15th, 2025 | Official Document |
| All Members | x |

**TABLE OF CONTENTS**

[1. PROJECT TITLE](#project-title)

[2. TEAM MEMBERS](#team-members)

[3. SUPERVISOR(S)](#supervisors)

[4. PROBLEM STATEMENT](#problem-statement)

[5. SURVEY / EXISTING SOLUTIONS](#survey-existing-solutions)

[6. OBJECTIVES AND SCOPE](#objectives-and-scope)

[6.1. Objectives:](#objectives)

[6.2. Scope](#scope)

[7. CONSTRAINTS AND ASSUMPTIONS](#constraints-and-assumptions)

[8. TARGET USERS / STAKEHOLDERS](#target-users-stakeholders)

[9. TECHNOLOGY STACK](#technology-stack)

[10. METHODOLOGY & DEVELOPMENT PLAN](#methodology-development-plan)

[11. SYSTEM ARCHITECTURE OVERVIEW](#system-architecture-overview)

[12. POTENTIAL RISKS AND MITIGATION STRATEGIES](#potential-risks-and-mitigation-strategies)

[13. EXPECTED OUTCOMES / DELIVERABLES](#expected-outcomes-deliverables)

[14. REFERENCES](#references)

**LIST OF TABLE****S**

[**Table 1:** Team Member ](#_Toc213761450)

[**Table 2:** Existing Solutions ](#_Toc213761451)

[**Table 3:** Technologies/Tools ](#_Toc213761452)

[**Table 4:** Risks and Mitigation ](#_Toc213761453)

**LIST OF FIGURES**

[**Figure 1:** System Overview Diagram ](#_Toc207065317)

**LIST OF ABBREVIATIONS**

| Acronym | Explain |
|---|---|
------------- -----------------------------------------------------------------
| IDS | Intrusion Detection System |
| IPS | Intrusion Prevention System |
| SIEM | Security Information and Event Management |
| IOC | Indicators of Compromise |
| SPF | Sender Policy Framework |
| DKIM | DomainKeys Identified Mail |
| DMARC | Domain-based Message Authentication, Reporting, and Conformance |
| API | Application Programming Interface |
| SNI | Server Name Indication (TLS extension) |
| ONNX | Open Neural Network Exchange |
| FP | False Positive |
| FN | False Negative |

# PROJECT TITLE

PhishLens - Machine Learning-Enhanced Multi-Layer Phishing Detection System

# TEAM MEMBERS

| NAME | SID | Email | Role |
|---|---|---|---|
------------------- ------------- ----------------------------- ---------------------------------------------------
| Huynh Sy Thuong | 28219005533 | huynhsithuong1905@gmail.com | Project Manager, System Engineer, Technical Lead |
| Nguyen Quang Minh | 28219102052 | minhkpka20016@gmail.com | Tester, Documentation Specialist, Network Support |
| Nguyen Tu Quyen | 28201205213 | tuquyen9404@gmail.com | Documentation, Researcher, Data Support |

  : **Table 1:** Team Member

# SUPERVISOR(S)

**MSc. Tran Ban Thach** -- Faculty of Information Technology, Duy Tan University.

Email: tranbanthach@dtu.edu.vn

# PROBLEM STATEMENT

Email remains the single most effective and exploited vector for cyberattacks. Cleverly disguised emails that mimic trusted organizations or colleagues to steal credentials, spread malware, or gain unauthorized access to internal systems.

The core problem is that traditional email defenses are reactive, fragmented, and insufficient for modern phishing threats**.**

- **User behavior is unpredictable.**\
  Even well-trained staff can be deceived by modern phishing campaigns that use real corporate logos, personalized details, and compromised sender domains. Awareness training is helpful but cannot fully eliminate human error.

- **Existing filters are easily bypassed.**\
  Conventional spam filters like SpamAssassin or Rspamd rely on static rules and blocklists. Attackers now automate domain registration, dynamically generate payload URLs, and use encrypted communication --- leaving these filters blind to zero-day phishing domains.

- **Phishing evolves faster than rule updates.**\
  A phishing domain can appear, launch, and disappear in under six hours. Rule-based systems or third-party reputation feeds cannot adapt in time, creating a critical exposure window.

- **Fragmented protection increases response time.**\
  In many enterprises, email filtering, DNS blocking, and SIEM monitoring operate in silos. Security teams must manually piece together evidence across systems to understand a single phishing incident --- wasting crucial minutes during an active compromise.

- **Cloud-based email security is not always suitable.**\
  While platforms like Microsoft 365 and Gmail offer strong built-in filters, many organizations in finance, healthcare, government, and education cannot depend solely on external providers due to compliance, data sovereignty, or infrastructure isolation requirements.

Phishing detection today requires more than heuristics or awareness --- it needs an intelligent, adaptive, and locally controlled defense.

PhishLens is designed to solve this: an on-premises, machine learning--enhanced, multi-layer phishing detection system focused primarily on email-based threats, capable of learning new patterns, correlating cross-layer data, and reducing the time between detection and response.

# SURVEY / EXISTING SOLUTIONS

| **System**                                                           | **Solution Description**                                                  | **Limitation**                                                                                    |
+======================================================================+:==========================================================================+:==================================================================================================+
| Cloud-based Security Suites (Microsoft 365 Defender, Gmail Security) | Offers AI-backed protection with integrated ecosystem tools.              |   --                                                                                              |
|                                                                           |   --
|                                                                           | Not customizable, lacks on-premises control; unsuitable for regulated or air-gapped environments.
| Reputation-based Blocking (Google SafeBrowsing, VirusTotal) | Blocks known malicious URLs and domains. | -------------------------------------------------- Fails against newly registered phishing domains. -------------------------------------------------- -------------------------------------------------- -- -- |
|---|---|---|
| ------------------------------------- Spam Filters (Rspamd, SpamAssassin) ------------------------------------- ------------------------------------- | ----------------------------------------------------------------------- Detect spam/phishing through rules, heuristics, and Bayesian scoring. ----------------------------------------------------------------------- ----------------------------------------------------------------------- | Ineffective against zero-day phishing, image-based attacks, or domain impersonation. |
: **Table 2:** Existing Solutions

**\**

**Project Differences**:

PhishLens fills this gap with a hybrid model: combining traditional filtering (Rspamd) with ML-driven URL and HTML analysis, synchronized DNS defense, and SIEM-based visibility --- all under local administrative control.

# OBJECTIVES AND SCOPE

## Objectives:

The PhishLens project aims to develop and demonstrate a complete on-premises solution that can identify and prevent phishing emails before they reach users. Its primary objectives are to:

- **Detect and block phishing emails** using adaptive Machine Learning classification integrated directly into the mail gateway (Postfix + Rspamd).

- **Analyze embedded URLs and attachments** through feature extraction and model inference to identify zero-day phishing campaigns.

- **Enhance resilience with multi-layer integration:** correlate findings between the Mail Gateway, DNS (RPZ), and SIEM for contextual threat analysis.

- **Ensure visibility and compliance:** provide administrators with real-time dashboards, alerts, and unified log correlation through Wazuh.

- **Demonstrate practicality:** build a working enterprise prototype replicating a real-world environment using VMware and pfSense, with defined performance and accuracy metrics.

## Scope

Included Components

| ######## Layer                       | ######## Functionality                                                                                                                                |
+:=====================================+=======================================================================================================================================================+
| Mail Gateway (Postfix + Rspamd + ML) | Core of phishing email detection. Implements SPF/DKIM/DMARC validation, Lua-based ML integration for URL/HTML analysis, and quarantine workflows.     |
| pfBlockerNG | Blocks known phishing or malicious domains using feeds from PhishTank, Abuse.ch, and internal datasets. |
|---|---|
| SIEM (Wazuh) | Aggregates logs from mail, DNS, and firewall; correlates phishing-related alerts; visualizes incidents; and issues notifications via Discord or email |
| Alerting Layer | Sends real-time alerts for phishing detections to administrators for rapid containment. |
> **Excluded Components**

- Malware sandboxing or DDoS protection

- External web filtering or endpoint protection

- Advanced behavioral ML on user endpoints (planned for enterprise version)

# CONSTRAINTS AND ASSUMPTIONS

**Constraints:**

- Resource allocation -- The solution must operate primarily on existing enterprise infrastructure, leveraging open-source components (Postfix, Rspamd, Wazuh) to control licensing costs. Performance benchmarks will be verified during testing.

- Integration with existing workflows -- The design must integrate with corporate environments (mail servers, DNS resolvers, firewalls, SIEM) without disrupting daily operations. Pilot testing and user acceptance testing will validate compatibility.

- Performance requirements -- Machine learning and multi-layer inspection should not cause measurable degradation of mail or network throughput. Load testing will confirm acceptable latency and throughput thresholds.

- Operational complexity -- Security operations must remain manageable by an enterprise IT/security team. Evaluation will measure administrative overhead (e.g., time to review alerts, number of manual interventions required).

- Scope of protection -- The system focuses on email phishing defense. Broader threats (DDoS, WAF, malware sandboxing) are out of scope and documented as exclusions to avoid scope creep.

**Assumptions:**

- Enterprise-controlled environment -- All employee communications traverse the organization's mail, DNS, and network gateways, allowing consistent enforcement. If users bypass these controls (e.g., using personal mail or mobile data), coverage is reduced.

- Centralized policy enforcement -- Corporate policies require employees to use managed infrastructure. If enforcement is weak, system efficacy decreases.

- Threat intelligence availability -- The enterprise can access and update open/commercial feeds (e.g., PhishTank, Abuse.ch). If feeds are stale or unavailable, detection rates may fall.

- Skilled IT/security staff -- Administrators are available to manage SIEM dashboards, tune ML thresholds, and respond to alerts. If staffing is inadequate, alerts may be missed.

- Compliance-driven deployment -- The system is assumed necessary for industries where regulations require on-premises control. If the enterprise does not face such obligations, simpler cloud-based solutions may be more cost-effective.

# TARGET USERS / STAKEHOLDERS

- **End-users:** Employees using email in a networked environment.

- **System administrators:** Monitor the system and respond to alerts.

- **Organizations:** Small and medium businesses or schools that require a lightweight and cost-effective phishing prevention system.

# TECHNOLOGY STACK

| Layers | Technologies/Tools |
|---|---|
------------------- ---------------------------------------------------
| Mail Gateway | Postfix |
| AI/ML Classifier | Python |
| DNS Resolver | pfBlockerNG, IOC source: PhishTank, Abuse.ch |
| SIEM | Wazuh |
| Alerting | Wazuh Alerting |
| Demo Lab | VMware |

  : **Table 3:** Technologies/Tools

# METHODOLOGY & DEVELOPMENT PLAN

**Development Methodology: Waterfall**

Phases are done in order, with clear outputs from each phase feeding the next.

**Phase 1. Requirements (Week 1--2)**

- Define inputs/outputs per layer; confirm latency and accuracy targets.

- Output: Requirements Spec (I/O, KPIs, success criteria).

**Phase 2. System & Data Design (Week 3--4)**

- Design architecture, data flow, RPZ structure, log schema, ML feature list.

- Output: High-level Design (HLD), Data & Feature Spec.

**Phase 3. Implementation (Week 5--8)**

- Build ML models; export ONNX; deploy **FastAPI** ML service.

- Write **Rspamd Lua plugin** to call ML; implement RPZ update scripts.

- Set up Suricata inline; configure Wazuh ingestion.

- Output: Running components in lab.

**Phase 4. Integration & System Testing (Week 9--11)**

- Connect mail → ML → DNS Block → Wazuh end-to-end.

- Create test scenarios (clean vs phishing URLs); fix defects.

- Output: Integrated system, test report.

**Phase 5. Performance & Evaluation (Week 12--14)**

- Measure ML latency accuracy (precision/recall/F1), false positives.

- Tune thresholds; add caching if needed.

- Output: Evaluation report and metrics.

**Phase 6. Documentation & Demo (Week 15--16)**

- Prepare user/admin guide, API docs, diagrams, and demo video.

- Output: Final report and demo package.

# SYSTEM ARCHITECTURE OVERVIEW

![**Figure 1:** System Overview Diagram](../03_So-do-he-thong/system-architecture-overview.png)

# POTENTIAL RISKS AND MITIGATION STRATEGIES

| Risk | Mitigation Strategy |  |  |  |
|---|---|---|---|---|
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- Disruption of Business Email Flow -- Strict filters or false positives may block legitimate executive or customer emails, affecting operations and trust. ----------------------------------------------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -- -- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- Deploy in monitor/quarantine mode initially; implement allow-list for critical partners; regular review of flagged cases; staged rollout by department to reduce impact. -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -- -- |  |  |  |
| +---------------------------------------------------------------+---------------------------------------------------------------+ +:==============================================================+:==============================================================+ +-------------------------------------------------------------------------------------------------------------------------------+ -- -- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ Operational Overhead -- Security teams may be overwhelmed by the volume of alerts, leading to fatigue and slower response. ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ -- -- |  |  | Use SIEM automation to prioritize by severity; introduce correlation rules to reduce noise; provide clear dashboards and escalation workflows; allocate dedicated SOC staff. |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- Integration Challenges -- System may not integrate cleanly with existing enterprise mail servers, DNS infrastructure, or identity management systems. ------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------- -- -- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- Conduct pilot deployment; ensure compatibility testing with AD/LDAP and existing MTA/DNS; involve enterprise architects early; provide rollback plan for any integration issues. ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -- -- |  |  |  |
| ------------------------------------------------------------------------------------------------------------------------------------------ User Bypass of Controls -- Employees using personal email accounts, mobile data, or external DNS resolvers may bypass protection layers. ------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------ -- -- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ Enforce firewall rules to force corporate DNS usage; monitor outbound traffic for shadow IT; update security policies; reinforce user training with periodic phishing simulations. ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ -- -- |  |  |  |
| --------------------------------------------------------------------------------------------------------------------------------------------- Performance Degradation -- Inline inspection and ML inference may cause latency in email delivery or network traffic under enterprise load. --------------------------------------------------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------- -- -- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- Optimize ML models; deploy caching; scale ML and IPS horizontally; monitor system performance against SLAs; ensure capacity planning before full rollout. ----------------------------------------------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -- -- |  |  |  |
| -------------------------------------------------------------------------------------------------------------------- Change Management Resistance -- Employees or departments may resist new controls, claiming disruption to workflow. -------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------- -- -- | Involve stakeholders early; communicate value clearly; provide exception handling process; phase deployment gradually with feedback loops. |  |  |  |
: **Table 4:** Risks and Mitigation

# EXPECTED OUTCOMES / DELIVERABLES

When fully implemented, the project is expected to deliver not only a working prototype but also tangible business value for enterprises requiring strong anti-phishing email defenses. The outcomes can be grouped into three categories:

> **Functional Security Capabilities**

- **Multi-layer protection pipeline**: A working integration of Mail Gateway, DNS RPZ, IPS, and SIEM, providing layered interception of phishing attempts at every stage (email, DNS resolution, and network traffic).

- **Machine Learning--enhanced detection**: A trained and deployed ML model capable of identifying novel or zero-day phishing URLs with higher accuracy than rule-based methods.

- **Centralized visibility and correlation**: A unified SIEM dashboard linking email events, DNS queries, and network traffic, giving administrators full traceability of the attack chain.

- **Automated alerting workflows**: Real-time alerts delivered to administrators and end-users, ensuring threats are visible and actionable without delay.

> **Compliance and Operational Benefits**

- **On-premises deployment**: Full control of data and logs, supporting compliance with GDPR, HIPAA, ISO 27001, and sector-specific requirements for sovereignty and accountability.

- **Audit-ready reporting**: Centralized logs and correlation reports that can be used for regulatory audits or internal governance reviews.

- **Defined KPIs**: Benchmarked performance metrics (e.g., detection accuracy, false positive/negative rates, latency, mean time to respond) to evaluate system effectiveness in enterprise conditions.

> **Knowledge and Process Deliverables**

- **Technical documentation**: Deployment guides, system architecture diagrams, and administrator manuals for operating and maintaining the solution.

- **Training materials**: Guidance for IT/security teams on tuning ML thresholds, reviewing alerts, and maintaining compliance reporting.

- **Evaluation and demo package**: Test scenarios, results, and demonstration materials showcasing phishing attack/defense workflows for stakeholders and decision-makers.

> **Summary**
>
> **By completing this project, an enterprise gains**: a functioning multi-layer phishing defense system, increased resilience against zero-day threats, unified monitoring for faster response, compliance-ready audit trails, and practical documentation and training for long-term sustainability.

# REFERENCES

Rendall, K., Nisioti, A., & Mylonas, A. (2020). *Towards a multi‑layered phishing detection*. Sensors, 20(16), 4540. <https://doi.org/10.3390/s20164540>

Kapan, S. (2023). Improved Phishing Attack Detection with Machine Learning. *Applied Sciences, 13*(24), Article 13269. <https://www.mdpi.com/2076-3417/13/24/13269>

Lomas, A. (2014). *Implementation and use of DNS RPZ in malware and phishing defence* \[White paper\]. SANS Institute. <https://www.sans.org/white-papers/34535/>

Kavya, S., & Sumathi, D. (2025). *Staying ahead of phishers: A review of recent advances and emerging methodologies in phishing detection*. *Artificial Intelligence Review, 58*, Article 50. <https://doi.org/10.1007/s10462-024-11055-z>
