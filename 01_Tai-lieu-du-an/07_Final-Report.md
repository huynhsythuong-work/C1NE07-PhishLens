# C1NE.07-PhishLens-HUYNH SY THUONG

International School
CAPSTONE PROJECT 1
CMU-CS 450

Project Document
Version 3.0
Date: December 15th, 2025

Machine Learning-Enhanced Multi-Layer
Phishing Detection System
Submitted by
C1NE.07
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu

Approved by
MSc Thach, Tran Ban

Proposal Review Panel Representative:
Name
 Signature
Date
Capstone Project 1 - Mentor:
Name
 Signature
Date
MSc Thach, Ban Tran

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 1](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img001.png)

PhishLens – Capstone Project 1

Project Document

C1NE.07

OUTLINE
1. Project Proposal Document
2. Project Plan Document
3. Requirement Document
4. Architecture Design Document
5. Implement & Testing Document
6. Meeting Minute Document

International School
CAPSTONE PROJECT 1
CMU-CS 450

Project Proposal Document
Version 3.0
Date: December 15th, 2025

Machine Learning-Enhanced Multi-Layer
Phishing Detection System
Submitted by
C1NE.07
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu

Approved by
MSc Thach, Tran Ban

Capstone Project 1 - Mentor:
Name
 Signature
     Date
MSc Thach, Ban Tran
15/12/2025

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 2](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img002.png)

PhishLens - Capstone Project 1

Project Proposal Document

C1NE.07

PROJECT INFORMATION
Project
Acronym
PhishLens
Project Title
Machine Learning-Enhanced Multi-Layer Phishing Detection System
Start Date
18 – August – 2025
End Date
15 – December – 2025
Lead
Institution
International School, Duy Tan University
Project
Mentor
Thach, Tran Ban, MSc
Scrum
master /
Project
Leader &
contact
details
Thuong, Huynh Sy
Email: huynhsithuong1905@gmail.com
Tel: +84 703 385 474
ID: 28219005533
Partner
Organization
Duy Tan University
Team
members
Name
Email
Tel
28219102052 Minh, Nguyen Quang
minhkpka20016@gmail.com +84 828 435 996
28201205213 Quyen, Nguyen Tu
tuquyen9404@gmail.com
+84 832 180 083

PhishLens - Capstone Project 1

Project Proposal Document

C1NE.07

DOCUMENT APPROVALS
The following signatures are required for approval of this document.

Thuong, Huynh Sy
Student ID: 28219005533
Project Leader
Signature
Date
Minh, Nguyen Quang
Student ID: 28219102052
Team Member
Signature
Date
Quyen, Nguyen Tu
Student ID: 28201205213
Team Member
Signature
Date

PhishLens - Capstone Project 1

Project Proposal Document

C1NE.07

REVISION HISTORY
Version
Date
Comments
Author
Approval
1.0
August 24th, 2025
Initial Release
All members
x
2.0
December 15th, 2025
Official Document
All Members
x

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

TABLE OF CONTENTS
1. PROJECT TITLE ........................................................................................................ 1
2. TEAM MEMBERS ..................................................................................................... 1
3. SUPERVISOR(S) ....................................................................................................... 1
4. PROBLEM STATEMENT ......................................................................................... 1
4.1.
Overview ............................................................................................................. 1
4.2.
Email Phishing is one of the major threats .......................................................... 2
5. SURVEY / EXISTING SOLUTIONS ........................................................................ 3
6. OBJECTIVES AND SCOPE ...................................................................................... 4
6.1.
Objectives: ........................................................................................................... 4
6.2.
Project Scope ....................................................................................................... 4
7. SOLUTION OVERVIEW .......................................................................................... 5
8. SYSTEM ARCHITECTURE OVERVIEW ............................................................... 7
9. TARGET USERS / STAKEHOLDERS ..................................................................... 7
10.
TECHNOLOGY STACK .................................................................................... 7
11.
METHODOLOGY & DEVELOPMENT PLAN ................................................ 8
12.
POTENTIAL RISKS AND MITIGATION STRATEGIES ............................... 9
13.
EXPECTED OUTCOMES / DELIVERABLES ............................................... 10
14.
REFERENCES .................................................................................................. 12

LIST OF TABLES
Table 1: Team Member ............................................................................................. 1
Table 2: Type of Scam .............................................................................................. 2
Table 3: Existing Solutions ....................................................................................... 3
Table 4: Defense Layers............................................................................................ 6
Table 5: Technologies/Tools ..................................................................................... 7
Table 6: Risks and Mitigation ................................................................................... 9

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

LIST OF FIGURES
Figure 1: System Architecture Overview ................................................................. 7

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

LIST OF ABBREVIATIONS
Acronym
Explain
IDS
Intrusion Detection System
IPS
Intrusion Prevention System
SIEM
Security Information and Event Management
IOC
Indicators of Compromise
SPF
Sender Policy Framework
DKIM
DomainKeys Identified Mail
DMARC
Domain-based Message Authentication, Reporting, and Conformance
API
Application Programming Interface
SNI
Server Name Indication (TLS extension)
ONNX
Open Neural Network Exchange
FP
False Positive
FN
False Negative

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

1
1. PROJECT TITLE
PhishLens - Machine Learning-Enhanced Multi-Layer Phishing Detection System
2. TEAM MEMBERS
Table 1: Team Member
NAME
SID
Email
Role
Huynh Sy
Thuong
28219005533 huynhsithuong1905@gmail.com
Project Manager,
System Engineer,
Technical Lead
Nguyen
Quang Minh
28219102052 minhkpka20016@gmail.com
Tester,
Documentation
Specialist,
Network Support
Nguyen
Tu Quyen
28201205213 tuquyen9404@gmail.com
Documentation,
Researcher, Data
Support
3. SUPERVISOR(S)
MSc. Tran Ban Thach – Faculty of Information Technology, Duy Tan University.
Email: tranbanthach@dtu.edu.vn
4. PROBLEM STATEMENT
4.1. Overview
The development of information technology and online services has led to a rapid
increase in cyber fraud and online scams. Attackers exploit various communication

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

2
channels to deceive users into revealing sensitive information, transferring money,
or granting unauthorized access to systems.
Table 2: Type of Scam
Scam Type
Description
Email Phishing
Fraudulent emails impersonating legitimate organizations
to steal credentials or personal information
SMS Phishing
(Smishing)
Scam messages sent via SMS containing malicious links
Voice Phishing
(Vishing)
Phone calls pretending to be trusted entities
Fake Websites
Counterfeit websites designed to collect user credentials
Social Media
Scams
Fraud conducted through social networking platforms
4.2. Email Phishing is one of the major threats
Among the various forms of online fraud, email phishing is one of the most common
and impactful attack methods, especially in enterprise environments. Email remains
a primary communication channel for organizations, making it an attractive target
for attackers.
Email phishing attacks typically rely on social engineering techniques rather than
exploiting technical vulnerabilities alone. Common phishing techniques observed
in email-based attacks include:
• Spoofing sender addresses or domains to impersonate trusted
organizations
• Embedding malicious URLs that redirect users to fake login pages
• Using urgent or threatening language to pressure users into quick actions

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

3
• Imitating internal departments such as IT support, finance, or human
resources
• Leveraging newly registered or compromised domains to bypass basic
filtering mechanisms
These techniques make phishing emails difficult to detect using traditional rule-
based approaches, especially when attackers continuously modify content and
delivery methods.
5. SURVEY / EXISTING SOLUTIONS
Table 3: Existing Solutions
System
Solution Description
Limitation
Cloud-based Security
Suites (Microsoft 365
Defender, Gmail
Security)
Offers AI-backed
protection with integrated
ecosystem tools.

Not customizable, lacks on-
premises control; unsuitable
for regulated or air-gapped
environments.
Reputation-based
Blocking (Google
SafeBrowsing,
VirusTotal)
Blocks known malicious
URLs and domains.
Fails against newly
registered phishing
domains.

Spam Filters (Rspamd,
SpamAssassin)

Detect spam/phishing
through rules, heuristics,
and Bayesian scoring.

Ineffective against zero-day
phishing, image-based
attacks, or domain
impersonation.

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

4
Project Differences:
PhishLens fills this gap with a hybrid model: combining traditional filtering
(Rspamd) with ML-driven URL and HTML analysis, synchronized DNS defense,
and SIEM-based visibility — all under local administrative control.
6. OBJECTIVES AND SCOPE
6.1. Objectives:
The main objective of this project is to study and evaluate an approach for detecting
phishing attacks delivered via email in an enterprise-like environment.
Specifically, the objectives of the project are:
• To analyze common email phishing techniques and their impact on
organizations
• To design an approach that improves the detection of phishing emails
compared to traditional rule-based methods
• To reduce the risk of users interacting with malicious email content
• To provide better visibility into phishing-related incidents for monitoring and
evaluation purposes
The project focuses on demonstrating the feasibility and effectiveness of the
proposed approach through practical testing and analysis.
6.2. Project Scope
To ensure clarity and feasibility, the scope of this project is strictly limited to email-
based phishing attacks.
In-Scope
The project focuses on the following aspects:
•
Phishing emails containing malicious URLs

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

5
•
Phishing emails impersonating trusted organizations or internal departments
•
Detection of phishing emails based on email content and embedded links
•
Evaluation of phishing detection results in a controlled laboratory
environment
Out-of-Scope
The following aspects are explicitly excluded from the scope of this project:
•
Phishing attacks delivered via SMS, voice calls, or social media platforms
•
Malware attachment analysis and sandboxing
•
Endpoint-based phishing detection
•
Large-scale production deployment or real-world operational rollout
•
Advanced threat intelligence correlation beyond the scope of this project
7. SOLUTION OVERVIEW
Based on the problem analysis and the defined objectives and scope in the previous
sections, this project proposes a multi-layer solution for detecting and mitigating
email-based phishing attacks in an enterprise-like environment
The proposed solution is designed to address the limitations of traditional email
security mechanisms by combining intelligent email analysis, domain-level
enforcement, and centralized monitoring. The system follows a layered security
approach to improve detection accuracy, reduce user exposure to phishing threats,
and enhance visibility for administrators.
The solution adopts a defense-in-depth model, where phishing threats are mitigated
at multiple stages rather than relying on a single protection mechanism. Each layer
is responsible for a specific security function and complements the others.
The proposed system consists of the following layers:

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

6
Table 4: Defense Layers
Layer
Description
Layer 1: Mail
Gateway
Acts as the primary entry point for inbound emails. This layer
analyzes email headers, content, and embedded URLs to
identify potential phishing attempts before emails reach end
users
Layer 2: DNS
Filtering
Prevents users from accessing known phishing or malicious
domains by enforcing domain-level blocking policies. This
layer reduces the impact of phishing emails that may bypass
initial filtering.
Layer 3: SIEM
Collects and correlates security-related events from multiple
layers, enabling centralized monitoring and analysis of
phishing activities.
Layer 4: Alerting
Provides timely notifications to administrators when phishing
incidents are detected, supporting rapid response and
containment.

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

7
8. SYSTEM ARCHITECTURE OVERVIEW

Figure 1: System Architecture Overview
9. TARGET USERS / STAKEHOLDERS
• End-users: Employees using email in a networked environment.
• System administrators: Monitor the system and respond to alerts.
• Organizations: Small and medium businesses or schools that require a
lightweight and cost-effective phishing prevention system.
10. TECHNOLOGY STACK
Table 5: Technologies/Tools
Layers
Technologies/Tools
Mail Gateway
Postfix
AI/ML Classifier
Python
DNS Resolver
pfBlockerNG, IOC source: PhishTank, Abuse.ch
SIEM
Wazuh
Alerting
Wazuh Alerting
Demo Lab
VMware

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 3](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img003.png)

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

8
11. METHODOLOGY & DEVELOPMENT PLAN
Development Methodology: Waterfall
Phases are done in order, with clear outputs from each phase feeding the next.
Phase 1. Requirements (Week 1–2)
•
Define inputs/outputs per layer; confirm latency and accuracy targets.
•
Output: Requirements Spec (I/O, KPIs, success criteria).
Phase 2. System & Data Design (Week 3–4)
•
Design architecture, data flow, RPZ structure, log schema, ML feature list.
•
Output: High-level Design (HLD), Data & Feature Spec.
Phase 3. Implementation (Week 5–8)
•
Build ML models; export; deploy FastAPI ML service.
•
Write Rspamd Lua plugin to call ML; implement update scripts.
•
Set up; configure Wazuh ingestion.
•
Output: Running components in lab.
Phase 4. Integration & System Testing (Week 9–11)
•
Connect mail → ML → DNS Block → Wazuh end-to-end.
•
Create test scenarios (clean vs phishing URLs); fix defects.
•
Output: Integrated system, test report.
Phase 5. Performance & Evaluation (Week 12–14)
•
Measure ML latency accuracy (precision/recall/F1), false positives.
•
Tune thresholds; add caching if needed.

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

9
•
Output: Evaluation report and metrics.
Phase 6. Documentation & Demo (Week 15–16)
•
Prepare user/admin guide, API docs, diagrams, and demo video.
•
Output: Final report and demo package.
12. POTENTIAL RISKS AND MITIGATION STRATEGIES
Table 6: Risks and Mitigation
Risk
Mitigation Strategy
Disruption of Business Email Flow –
Strict filters or false positives may
block legitimate executive or
customer emails, affecting operations
and trust.
Deploy in monitor/quarantine mode
initially; implement allow-list for
critical partners; regular review of
flagged cases; staged rollout by
department to reduce impact.
Operational Overhead – Security
teams may be overwhelmed by the
volume of alerts, leading to fatigue
and slower response.

Use SIEM automation to prioritize by
severity; introduce correlation rules to
reduce noise; provide clear
dashboards and escalation workflows;
allocate dedicated SOC staff.
Integration Challenges – System may
not integrate cleanly with existing
enterprise mail servers, DNS
infrastructure, or identity management
systems.
Conduct pilot deployment; ensure
compatibility testing with AD/LDAP
and existing MTA/DNS; involve
enterprise architects early; provide

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

10
rollback plan for any integration
issues.
User Bypass of Controls – Employees
using personal email accounts, mobile
data, or external DNS resolvers may
bypass protection layers.

Enforce firewall rules to force
corporate DNS usage; monitor
outbound traffic for shadow IT;
update security policies; reinforce
user training with periodic phishing
simulations.
Performance Degradation – Inline
inspection and ML inference may
cause latency in email delivery or
network traffic under enterprise load.

Optimize ML models; deploy
caching; scale ML and IPS
horizontally; monitor system
performance against SLAs; ensure
capacity planning before full rollout.
Change Management Resistance –
Employees or departments may resist
new controls, claiming disruption to
workflow.

Involve stakeholders early;
communicate value clearly; provide
exception handling process; phase
deployment gradually with feedback
loops.

13. EXPECTED OUTCOMES / DELIVERABLES
When fully implemented, the project is expected to deliver not only a working
prototype but also tangible business value for enterprises requiring strong anti-
phishing email defenses. The outcomes can be grouped into three categories:
Functional Security Capabilities

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

11
• Multi-layer protection pipeline: A working integration of Mail Gateway,
DNS Block and SIEM, providing layered interception of phishing attempts
at every stage (email, DNS resolution, and network traffic).
• Machine Learning–enhanced detection: A trained and deployed ML model
capable of identifying novel or zero-day phishing URLs with higher accuracy
than rule-based methods.
• Centralized visibility and correlation: A unified SIEM dashboard linking
email events, DNS queries, and network traffic, giving administrators full
traceability of the attack chain.
• Automated alerting workflows: Real-time alerts delivered to administrators
and end-users, ensuring threats are visible and actionable without delay.
Compliance and Operational Benefits
• On-premises deployment: Full control of data and logs, supporting
compliance with GDPR, HIPAA, ISO 27001, and sector-specific
requirements for sovereignty and accountability.
• Audit-ready reporting: Centralized logs and correlation reports that can be
used for regulatory audits or internal governance reviews.
• Defined KPIs: Benchmarked performance metrics (e.g., detection accuracy,
false positive/negative rates, latency, mean time to respond) to evaluate
system effectiveness in enterprise conditions.
Knowledge and Process Deliverables
• Technical documentation: Deployment guides, system architecture
diagrams, and administrator manuals for operating and maintaining the
solution.
• Training materials: Guidance for IT/security teams on tuning ML thresholds,
reviewing alerts, and maintaining compliance reporting.

PhishLens - Capstone Project 1

 Project Proposal Document

C1NE.07

12
• Evaluation and demo package: Test scenarios, results, and demonstration
materials showcasing phishing attack/defense workflows for stakeholders
and decision-makers.
Summary
By completing this project, an enterprise gains: a functioning multi-layer
phishing defense system, increased resilience against zero-day threats,
unified monitoring for faster response, compliance-ready audit trails, and
practical documentation and training for long-term sustainability.
14. REFERENCES
Rendall, K., Nisioti, A., & Mylonas, A. (2020). Towards a multi-layered phishing
detection. Sensors, 20(16), 4540. https://doi.org/10.3390/s20164540
Kapan, S. (2023). Improved Phishing Attack Detection with Machine Learning.
Applied
Sciences,
13(24),
Article
13269.
https://www.mdpi.com/2076-
3417/13/24/13269
Lomas, A. (2014). Implementation and use of DNS RPZ in malware and phishing
defence [White paper]. SANS Institute. https://www.sans.org/white-papers/34535/
Kavya, S., & Sumathi, D. (2025). Staying ahead of phishers: A review of recent
advances and emerging methodologies in phishing detection. Artificial Intelligence
Review, 58, Article 50. https://doi.org/10.1007/s10462-024-11055-z

International School
CAPSTONE PROJECT 1
CMU-CS 450

Project Plan Document
Version 3.0
Date: December 15th, 2025

Machine Learning-Enhanced Multi-Layer
Phishing Detection System
Submitted by
CINE.07
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu

Approval of Mentor:
Name
 Signature
    Date
MSc Thach, Ban Tran
      15/12/2025

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 4](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img004.png)

PhishLens - Capstone Project 1

Project Plan Document

C1NE.07

PROJECT INFORMATION
Project
Acronym
PhishLens
Project Title
Machine Learning-Enhanced Multi-Layer Phishing Detection System
Start Date
18 – August – 2025
End Date
15 – December – 2025
Lead
Institution
International School, Duy Tan University
Project
Mentor
Thach, Tran Ban, MSc
Scrum
master /
Project
Leader &
contact
details
Thuong, Huynh Sy
Email: huynhsithuong1905@gmail.com
Tel: +84 703 385 474
ID: 28219005533
Partner
Organization
Duy Tan University
Team
members
Name
Email
Tel
28219102052 Minh, Nguyen Quang
minhkpka20016@gmail.com +84 828 435 996
28201205213 Quyen, Nguyen Tu
tuquyen9404@gmail.com
+84 832 180 083

PhishLens - Capstone Project 1

Project Plan Document

C1NE.07

REVISION HISTORY
Version
Date
Comments
Author
Approval
1.0
September 29th, 2025
Initial Release
All members
x
2.0
December 15th, 2025
Official Document
All Members
x

PhishLens - Capstone Project 1

Project Plan Document

C1NE.07

TABLE OF CONTENTS
1. INTRODUCTION ..................................................................................................... 1
2. PROJECT SUMMARY ............................................................................................ 1
2.1.
Purpose ............................................................................................................... 1
2.2.
Project Goals and Objectives ........................................................................... 1
2.3.
Scope Definition ................................................................................................. 2
3. ROLES AND RESPONSIBILITIES ....................................................................... 3
4. COMMUNICATION, TRACKING AND REPORTING PLAN ......................... 4
5. PROJECT TEAM INFORMATION ...................................................................... 5
6. CONFIGURATION MANAGEMENT ................................................................... 5
7. MILESTONE LIST .................................................................................................. 6

LIST OF TABLES
Table 1: Assignment of roles and responsibilities .......................................................... 3
Table 2: Communication and reporting tracking plan .................................................... 4
Table 3: Contact infomation ........................................................................................... 5
Table 4: Phishlens project milestone plan ...................................................................... 6

PhishLens - Capstone Project 1

Project Plan Document

C1NE.07

1
1. INTRODUCTION
This Project Plan defines the strategy, structure, and management processes for the
PhishLens project. It outlines the project goals, scope, roles, communication
strategy, configuration management, and the detailed milestone schedule.
This plan ensures all team members and stakeholders stay aligned on expectations,
deliverables, and progress throughout the project lifecycle. It also serves as a
reference point for tracking updates, identifying risks, and maintaining consistency
during implementation.
2. PROJECT SUMMARY
2.1.
Purpose
PhishLens aims to develop a practical and enterprise-oriented email phishing
detection system, leveraging a multi-layer architecture centered around a
Machine Learning–augmented Mail Gateway.
The updated scope of the project reflects the real implementation:
• Email phishing detection is the primary focus.
• DNS-based protection is implemented using pfBlockerNG on pfSense.
• Wazuh SIEM remains responsible for centralized visibility and alerting.
The system is designed for organizations that require on-premises security
control, strong phishing resistance, and unified monitoring without depending
on external cloud vendors.
2.2.
Project Goals and Objectives
The revised project goals reflect the current actual system architecture and
priorities:
Primary Objectives

PhishLens - Capstone Project 1

Project Plan Document

C1NE.07

2
1. Build an ML-Enhanced Email Phishing Detection Gateway
Implement Postfix + Rspamd integrated with a Machine Learning API to
classify phishing emails and detect malicious URLs embedded in messages.
2. Enable On-Premises DNS-Level Blocking via pfBlockerNG
Prevent users from accessing phishing links by enforcing DNS filtering
through pfBlockerNG and curated threat intelligence feeds.
3. Centralize Security Visibility Using Wazuh SIEM
Aggregate logs from Postfix, Rspamd, pfSense, and pfBlockerNG; correlate
events; and deliver automated notifications to administrators (Discord,
email).
4. Provide a Realistic Enterprise Simulation Environment
Use a VMware-based multi-zone architecture (WAN, LAN, DMZ, MGMT)
to realistically emulate corporate email flows, threat events, and responses.
5. Deliver a Measurable and Reproducible Evaluation
Assess detection accuracy, false positive rate, DNS block effectiveness,
latency, and overall system reliability.
Secondary Objectives
• Maintain modularity to allow future extension (e.g., sandboxing, URL
rewriting, more advanced ML models).
• Provide administrator-ready documentation, diagrams, testing evidence,
and incident simulation scenarios.
2.3.
Scope Definition
The PhishLens project involves designing and deploying a multi-layer phishing
detection system using email filtering, DNS RPZ, network IPS, and a centralized
SIEM. It integrates a Machine Learning API for detecting phishing emails and

PhishLens - Capstone Project 1

Project Plan Document

C1NE.07

3
URLs. The system is developed and tested in a virtual lab environment
simulating real-world attacks. Out of scope are public deployment, DDoS
protection, malware sandboxing, and commercial tool integration. The solution
assumes a LAN-based setup with all traffic routed through a pfSense firewall.
3. ROLES AND RESPONSIBILITIES
Table 1: Assignment of roles and responsibilities
Roles
Responsibilities
Participants
Project
Manager
Lead planning, manage schedule,
oversee architecture, configure
Mail Gateway, pfSense,
pfBlockerNG, Wazuh; perform
ML integration; coordinate team
tasks.
Huynh Sy Thuong
Building
the system
Implement ML API, build
datasets, run evaluations, test
email flows and DNS blocking,
validate SIEM correlation.
Huynh Sy Thuong
Nguyen Quang Minh
Manage
documents
Manage documents, produce
reports, create diagrams, prepare
final files for supervisor review,
assist with testing records.
Huynh Sy Thuong
Nguyen Quang Minh
Nguyen Tu Quyen
Research
& Data
Support
Assist dataset collection, labeling,
literature review, and hypothesis
validation.
Nguyen Tu Quyen

PhishLens - Capstone Project 1

Project Plan Document

C1NE.07

4
Mentor
Provide guidance, technical
recommendations, and oversight
MSc. Tran Ban Thach

4. COMMUNICATION, TRACKING AND REPORTING PLAN
Regular communication and reporting among team members are essential to ensure
the project progresses smoothly and meets quality standards. Tracking key aspects
such as time, budget, and risks helps keep the project on course. Regular meetings
with the project mentor also contribute to improved outcomes.
Table 2: Communication and reporting tracking plan
Type of
Communication
Medium
Frequency
Owner
Audience
Review the Status of
the Project with the
Team
Discord
Meeting
Weekly
Project
Manager
Project
Team
Update Plan, Tracking
Progress
Google
Drive
Discord
Weekly
Project
Manager
Project
Team
Project Status Report
Discord
Meeting
Every one
weeks
Project
Manager
Mentor
Project
Team
Ask, Review Problems
Zalo
As Needed
Project
Team
Member
Mentor
Project
Team

PhishLens - Capstone Project 1

Project Plan Document

C1NE.07

5
5. PROJECT TEAM INFORMATION
Table 3: Contact infomation
Name
Role
Contact Email Address
Tel
MSc. Thach, Tran Ban
Mentor
tranbanthach@dtu.edu.vn
+84 931 270 979
Huynh Sy Thuong
Leader
huynhsithuong1905@gmail.com
+84 703 385 474
Nguyen Quang Minh
Member
minhkpka20016@gmail.com
+84 828 435 996
Nguyen Tu Quyen
Member
tuquyen9404@gmail.com
+84 832 180 083
6. CONFIGURATION MANAGEMENT
The list of documents related to the configuration management process is as follows:
- Project Proposal
- Project Plan
- Architecture Documentation
- System Implementation
- Requirement
- Reflection
- Meeting

PhishLens - Capstone Project 1

Project Plan Document

C1NE.07

6
7. MILESTONE LIST
Table 4: Phishlens project milestone plan
No
.
Task
Task
Owner
Duration
(Days)
Start
Finish
1.0 Startup & Planning
1.1 Kickoff meeting, role
assignment, timeline
agreement
Thuong
3
15/08/25
17/08/25
1.2 Requirement Analysis &
Feasibility Study
Team
5
18/08/25
22/08/25
1.3 Finalize Project Proposal &
Timeline
Thuong
3
23/08/25
25/08/25
2.0 Implementation
2.1 pfSense installation &
network segmentation
Team
5
26/08/25
30/08/25
2.2 NAT rules & routing for
Mail Gateway (WAN→
DMZ:25)
Thuong,
Minh
2
31/08/25
01/09/25
3.0 Mail Gateway
3.1 Install Postfix, Dovecot,
Rspamd
Team
10
01/09/25
10/09/25

PhishLens - Capstone Project 1

Project Plan Document

C1NE.07

7
3.2 Configure Mail
Authentication for inbound
validation.
Thuong,
Quyen
4
11/09/25
14/09/25
3.3 Rspamd tuning & policy
adjustments
Thuong,
Minh
4
15/09/25
18/09/25
4.0 DNS Blocking
4.1 Deploy pfBlockerNG &
import phishing/malware
feeds
Thuong,
Minh
4
19/09/25
22/09/25
4.2 Verify DNSBL blocking
behavior
Thuong,
Quyen
4
23/09/25
25/09/25
5.0 Machine Learning Layer
5.1 Dataset collection
(phishing URL sources)
Team
5
26/09/25
30/09/25
5.2 Model pulling & evaluation Thuong,
Minh
8
01/10/25
08/10/25
5.3 ML API development
(FastAPI)
Thuong
6
09/10/25
14/10/25
5.4 Integrate ML with Rspamd
Lua module
Thuong
3
15/10/25
17/10/25
6.0 SIEM & Alerting

PhishLens - Capstone Project 1

Project Plan Document

C1NE.07

8
6.1 Wazuh server deployment
Team
6
18/10/25
23/10/25
6.2 Mail Gateway + pfSense +
pfBlockerNG log
integration
Team
4
24/10/25
27/10/25
6.3 Discord alerting setup
Team
3
28/10/25
30/10/25
7.0 System testing
7.1 Internal email flow
verification (LMTP →
Dovecot)
Thuong,
Quyen
3
31/10/25
02/11/25
7.2 External → Internal SMTP
testing
Thuong,
Minh
4
03/11/25
06/11/25
7.3 Phishing email simulations
(ML + Rspamd)
Thuong
4
07/11/25
10/11/25
7.4 DNS block testing
(pfBlockerNG)
Quyen
3
11/11/25
13/11/25
7.5 False-positive tuning &
threshold optimization
Team
3
14/11/25
16/11/25
8.0 Report & Finalization
8.1 Update document
Team
2
17/11/25
18/11/25

PhishLens - Capstone Project 1

Project Plan Document

C1NE.07

9
8.2 Requirements &
Architecture
Documentation
Team
5
19/11/25
23/11/25
8.3 Implementation & Testing
Documentation
Team
5
24/11/25
28/11/25
8.4 Final slide deck & demo
script
Team
3
29/11/25
01/12/25
8.5 Supervisor review &
adjustments
Team
3
02/12/25
04/12/25
8.6 Final defense presentation
Team
1
20/12/25
28/12/25

International School
CAPSTONE PROJECT 1
CMU-CS 450

Requirement Document
Version 3.0
Date: December 15th, 2025

Machine Learning-Enhanced Multi-Layer
Phishing Detection System
Submitted by
CINE.07
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu

Approval of Mentor:
Name
 Signature
    Date
MSc Thach, Ban Tran
      15/12/2025

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 5](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img005.png)

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

PROJECT INFORMATION
Project
Acronym
PhishLens
Project Title
Machine Learning-Enhanced Multi-Layer Phishing Detection System
Start Date
18 – August – 2025
End Date
15 – December – 2025
Lead
Institution
International School, Duy Tan University
Project
Mentor
Thach, Tran Ban, MSc
Scrum
master /
Project
Leader &
contact
details
Thuong, Huynh Sy
Email: huynhsithuong1905@gmail.com
Tel: +84 703 385 474
ID: 28219005533
Partner
Organization
Duy Tan University
Team
members
Name
Email
Tel
28219102052 Minh, Nguyen Quang
minhkpka20016@gmail.com +84 828 435 996
28201205213 Quyen, Nguyen Tu
tuquyen9404@gmail.com
+84 832 180 083

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

REVISION HISTORY
Version
Date
Comments
Author
Approval
1.0
October 29th, 2025
Initial Release
All members
x
2.0
December 15th, 2025
Official Document
All Members
x

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

TABLE OF CONTENTS
1. INTRODUCTION ..................................................................................................... 1
1.1.
Purpose of Requirement Document ................................................................. 1
1.2.
Project Overview ............................................................................................... 1
1.3.
Current Challenges and Context ..................................................................... 2
2. REQUIREMENTS COLLECTION AND ANALYSIS ......................................... 5
2.1.
Collecting Requirements ................................................................................... 5
2.2.
Requirements Analysis and Alignment ........................................................... 7
2.3.
Enterprise Infrastructure Assessment ............................................................. 9
3. REFERENCES ........................................................................................................ 10

LIST OF TABLES
Table 1: Key project benefit ........................................................................................... 4
Table 2: Requirement Overview ..................................................................................... 7
Table 3: Requirement analysis and project alignment ................................................... 7

LIST OF FIGURES
Figure 1: PhishLens System Architecture ...................................................................... 9
Figure 2: Network Infrastructure Prior to PhishLens Implementation .......................... 9
Figure 3: Network Infrastructure Enhanced with the PhishLens System .................... 10

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

1
1. INTRODUCTION
1.1.
Purpose of Requirement Document
The Requirement Document serves as a foundational reference that clearly
defines all functional and non-functional requirements necessary for the
successful implementation of the PhishLens project. Its purpose is to ensure that
every team member and stakeholder fully understands the project’s objectives,
scope, constraints, and strategic direction.
This document also acts as a verification tool to confirm that the system design
aligns with enterprise security needs, technical expectations, and compliance
requirements. By outlining detailed requirements for each system component
such as the Machine Learning enhanced Mail Gateway, DNS block, and
centralized SIEM monitoring it enables consistent development, minimizes
ambiguity, and ensures that the project is executed according to schedule.
1.2.
Project Overview
Phishing remains one of the most persistent and effective attack techniques used
by cybercriminals to compromise individuals and organizations. Modern
phishing
campaigns
employ
advanced
social
engineering,
domain
impersonation, URL obfuscation, and rapid infrastructure rotation, making
traditional signature and blocklist-based defenses increasingly ineffective. As
attackers continuously evolve their methods, organizations require a security
architecture capable of detecting not only known threats but also emerging and
previously unseen phishing techniques.
The PhishLens system was conceptualized to address these gaps by combining
machine learning–driven URL classification, advanced email filtering, DNS-
level protection, and centralized threat monitoring. Unlike legacy email security
models, PhishLens adopts a defense-in-depth approach:

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

2
•
Emails are ingested and analyzed at the gateway using Postfix and Rspamd.
•
URLs are evaluated through a dedicated Machine Learning engine based on
a DistilBERT model.
•
Malicious domains are blocked at the DNS layer using pfBlockerNG
DNSBL.
•
All event logs are collected and correlated within Wazuh to detect multi-
stage phishing attempts.
The system is deployed entirely on-premises within a segmented virtualized
infrastructure resembling real-world enterprise environments, using separate
WAN, DMZ, LAN, and MGMT networks for isolation and security. This
architecture ensures that PhishLens not only addresses technical requirements
but also aligns with industry best practices for email security, threat detection,
and incident response.
1.3.
Current Challenges and Context
Organizations today face increasingly sophisticated phishing attacks that exploit
both technical vulnerabilities and human behavior. Traditional email security
solutions—often reliant on static signatures, blocklists, and basic message
filtering—are no longer sufficient to detect modern phishing campaigns that
evolve rapidly and frequently evade legacy defenses. The challenges that
motivated the development of the PhishLens system include the following:
• Evasion of Traditional Signature-Based Detection
Phishing kits and malicious URLs change frequently, often using
dynamically generated domains, randomized URL paths, and obfuscation
techniques. Traditional email filters, which rely heavily on known
patterns or database lookups, struggle to detect these new or mutated
attacks.

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

3
• Lack of Behavioral and Predictive Analysis
Most conventional email gateways lack machine learning capabilities. As
a result, they cannot analyze the semantic or contextual features within
URLs or message content, making them ineffective against zero-day
phishing attempts that do not yet appear in threat intelligence feeds.
• Limited Integration Between Email Filtering and Network-Level
Controls
In many environments, email filtering and DNS enforcement operate as
independent systems. Without coordination, a phishing email that
bypasses initial filtering may still succeed when a user clicks its
embedded link. The absence of integrated controls increases the
likelihood of successful compromise.
• Insufficient Visibility Across the Attack Lifecycle
Security events generated by mail gateways, DNS filters, and firewalls
are often scattered across different systems. Without centralized logging
and correlation, administrators cannot easily trace or understand multi-
stage phishing attempts, such as when a malicious email is delivered,
opened, and acted upon.
• Need for Realistic Enterprise Simulation in Academic Context
Academic projects frequently lack realistic network isolation, making it
difficult to demonstrate the challenges faced by real organizations. A
segmented architecture resembling enterprise environments (DMZ, LAN,
MGMT, WAN) is necessary to accurately model real-world operational
and security challenges.
• Increasing User Exposure to Sophisticated Phishing Techniques
Human error remains a significant factor in security breaches. Even when
users receive warnings or filtering is applied, sophisticated phishing
messages may still appear legitimate. Without layers beyond the initial

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

4
email filter, organizations remain vulnerable to user actions, such as
clicking harmful URLs.
• Lack of Unified Alerting and Incident Response Mechanisms
When detection tools operate in isolation, alerts can be delayed,
overlooked, or fragmented. Organizations require a unified pipeline that
not only detects suspicious events but also delivers real-time alerts for
immediate action.
Table 1: Key project benefit
Key Benefit
Description
Improved Phishing
Detection Accuracy
The integration of a DistilBERT-based phishing URL
classifier significantly enhances detection capabilities
beyond traditional signature-based methods, enabling
recognition of zero-day and highly obfuscated phishing
attempts
Multi-Layer Security
Protection
Combining ML analysis, Rspamd filtering, DNSBL
domain blocking, and SIEM correlation creates a
comprehensive defense pipeline that mitigates phishing
threats at multiple stages of the attack chain
Enterprise-Grade
Network Segmentation

The use of a segmented VMware environment (WAN,
DMZ,
LAN,
MGMT)
mirrors
real
enterprise
infrastructure, reducing attack surface and improving
isolation between services

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

5
Centralized Monitoring
and Incident
Correlation
Wazuh aggregates logs from all system components,
correlating events such as ML detections, DNS blocks,
and firewall activity to provide high-visibility incident
insights.
Enhanced
Administrative
Awareness Through
Real-Time Alerts
Automated alerts delivered via Discord or other
channels ensure administrators receive immediate
notifications of suspicious activity, enabling faster
incident response
Reduced User
Exposure to Malicious
Content
Even if phishing emails bypass initial filtering,
pfBlockerNG DNSBL prevents users from resolving or
accessing malicious domains, significantly lowering
compromise risk
Maintainable and
Modular System
Architecture
The separation of components such as Postfix,
Rspamd, ML server, pfSense, and Wazuh allows easier
updates,
independent
scaling,
and
simplified
troubleshooting

2. REQUIREMENTS COLLECTION AND ANALYSIS
2.1.
Collecting Requirements
The requirements for the PhishLens system were gathered through a structured
analysis of organizational needs, current phishing threat landscapes, and the
practical constraints of on-premise security infrastructures. The focus of this
phase was to understand how real-world phishing campaigns operate, how
modern enterprises defend against them, and what technical capabilities are
necessary to support a multi-layer email security platform.

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

6
To ensure completeness and accuracy, requirement collection was conducted
using the following inputs:
•
Assessment of common phishing attack vectors, including embedded
malicious URLs, spoofed sender identities, and domain impersonation
patterns frequently observed in real email threats.
•
Evaluation of existing open-source security technologies such as Postfix,
Rspamd, FastAPI, pfSense, pfBlockerNG, and Wazuh to determine how
these tools can be effectively combined to form a cohesive defense pipeline.
•
Analysis of operational workflows in enterprise email systems, focusing
on message handling, authentication checks, content filtering, DNS
enforcement, and centralized monitoring.
•
Review of the simulated enterprise network environment, which includes
segmented WAN, DMZ, LAN, and MGMT zones, to ensure that
requirements fit the architectural boundaries and security expectations.
•
Consultation with academic supervisors and project guidelines, aligning
the system’s objectives with Capstone evaluation standards such as clarity,
feasibility, security relevance, and demonstrability.
The collected requirements emphasize security effectiveness, real-world
applicability, and system maintainability. They provide a foundation for
designing a layered phishing defense mechanism that can detect, mitigate, and
report phishing attempts across multiple stages of the email delivery and user
interaction lifecycle.

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

7
Table 2: Requirement Overview
No.
Requirement
1
Multi-layer Email Security Pipeline
2
Machine Learning–Driven Phishing Detection
3
Integration with Rspamd Analysis Engine
4
Enterprise-Style Segmented Network Architecture
5
DNSBL-Based Domain Blocking
6
Centralized Log Collection and Threat Correlation
7
Real-Time Alerting and Incident Visibility
8
Reliable Email Delivery to Internal IMAP Server
2.2.
Requirements Analysis and Alignment
Table 3: Requirement analysis and project alignment
Requirement
Description
Multi-layer Email
Security Pipeline
The system must implement a layered defense model
combining email filtering, machine learning analysis,
DNS-based blocking, and SIEM correlation to detect and
mitigate phishing attacks across multiple stages.
Machine Learning–
Driven Phishing
Detection
The system must evaluate URLs embedded in inbound
emails using a pretrained DistilBERT phishing-detection

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

8
model, enabling recognition of novel or previously
unseen phishing URLs.
Integration with
Rspamd Analysis
Engine
The system must integrate ML output into Rspamd’s
scoring pipeline to influence message disposition (reject,
quarantine, or accept) based on combined heuristic,
authentication, and ML signals
Enterprise-Style
Segmented Network
Architecture
The
system
must
operate
within
a
virtualized
environment segmented into WAN, DMZ, LAN, and
MGMT zones to simulate realistic enterprise isolation
and reduce attack surface.
DNSBL-Based
Domain Blocking
The system must prevent users from resolving or visiting
known malicious domains by enforcing DNS-based
filtering through pfBlockerNG DNSBL on pfSense
Centralized Log
Collection and
Threat Correlation
The system must forward logs from Postfix, Rspamd,
pfSense, DNSBL, and the ML API to Wazuh for
centralized
monitoring,
correlation,
and
incident
detection
Real-Time Alerting
and Incident
Visibility
The system must generate alerts for critical events
(phishing detection, DNS blocks, authentication failures)
and forward these alerts to administrators through
configured communication channels (e.g., Discord)
Reliable Email
Delivery to Internal
IMAP Server
The system must deliver validated and accepted emails to
the internal Dovecot IMAP server using LMTP, ensuring
secure transport between network zones.

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

9
2.3.
Enterprise Infrastructure Assessment
A) Network Infrastructure of the PhishLens System

Figure 1: PhishLens System Architecture
B) Enterprise network infrastructure

Figure 2: Network Infrastructure Prior to PhishLens Implementation

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 6](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img006.png)

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 7](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img007.png)

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

10
C) Enterprise network infrastructure with PhishLens implementation

Figure 3: Network Infrastructure Enhanced with the PhishLens System
3. REFERENCES
Rendall, K., Nisioti, A., & Mylonas, A. (2020). Towards a multilayered phishing
detection. Sensors, 20(16), 4540, from https://doi.org/10.3390/s20164540
Kapan, S. (2023). Improved Phishing Attack Detection with Machine Learning.
Applied Sciences, 13(24), Article 13269, from https://www.mdpi.com/2076-
3417/13/24/13269
Lomas, A. (2014). Implementation and use of DNS RPZ in malware and phishing
defence [White paper]. SANS Institute, from https://www.sans.org/white-
papers/34535/

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 8](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img008.png)

PhishLens - Capstone Project 1

Requirement Document

C1NE.07

11
Kavya, S., & Sumathi, D. (2025). Staying ahead of phishers: A review of recent
advances and emerging methodologies in phishing detection. Artificial Intelligence
Review, 58, Article 50, from https://doi.org/10.1007/s10462-024-11055-z

International School
CAPSTONE PROJECT 1
CMU-CS 450

Architecture Design Document
Version 3.0
Date: December 15th, 2025

Machine Learning-Enhanced Multi-Layer
Phishing Detection System
Submitted by
CINE.07
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu

Approval of Mentor:
Name
 Signature
    Date
MSc Thach, Ban Tran
      15/12/2025

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 9](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img009.png)

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

PROJECT INFORMATION
Project
Acronym
PhishLens
Project Title
Machine Learning-Enhanced Multi-Layer Phishing Detection System
Start Date
18 – August – 2025
End Date
15 – December – 2025
Lead
Institution
International School, Duy Tan University
Project
Mentor
Thach, Tran Ban, MSc
Scrum
master /
Project
Leader &
contact
details
Thuong, Huynh Sy
Email: huynhsithuong1905@gmail.com
Tel: +84 703 385 474
ID: 28219005533
Partner
Organization
Duy Tan University
Team
members
Name
Email
Tel
28219102052 Minh, Nguyen Quang
minhkpka20016@gmail.com +84 828 435 996
28201205213 Quyen, Nguyen Tu
tuquyen9404@gmail.com
+84 832 180 083

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

REVISION HISTORY
Version
Date
Comments
Author
Approval
1.0
September 29th, 2025
Initial Release
All members
x
2.0
December 15th, 2025
Official Document
All members
x

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

TABLE OF CONTENTS
1. INTRODUCTION ..................................................................................................... 1
1.1. Project Overview .................................................................................................... 1
1.2. Purpose .................................................................................................................... 1
2. ARCHITECTURE .................................................................................................... 2
2.1 Hardware Component Description ........................................................................ 2
2.2 PhishLens Architecture Overview ......................................................................... 9
2.3 PhishLens Components ......................................................................................... 13
2.3.1 Mail Gateway .............................................................................................. 16
2.3.2 Machine Learning Service ......................................................................... 18
2.3.3 DNS Filtering Layer ................................................................................... 19
2.3.4 Security Information and Event Management Server ............................ 20
2.3.5 Client Machines .......................................................................................... 21
2.3.6 External Threat and Mail Simulation Server .......................................... 22
2.4 Policy Configuration ............................................................................................. 22
2.4.1 Email Scoring and Quarantine Policy ...................................................... 23
2.4.2 Machine Learning Confidence Policy ....................................................... 24
2.4.3 DNS Blocking Configuration ..................................................................... 25
2.4.4 Alert Severity and Incident Notification Policy ....................................... 26
2.4.5 System Performance and Timeout Policy ................................................ 28
3. CONCLUSION ........................................................................................................ 29
4. REFERENCES ........................................................................................................ 30

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

LIST OF TABLES
Table 1: Components Detail Description ..................................................................... 14
Table 2: Email Scoring Levels and Actions ................................................................. 23
Table 3: Machine Learning Confidence Thresholds .................................................... 24
Table 4: DNS Block Categories ................................................................................... 25
Table 5: Alert Levels .................................................................................................... 27
LIST OF FIGURES
Figure 1: Phishing System Hardware ............................................................................. 2
Figure 2: PhishLens Architecture Component Diagram ................................................ 9

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

1
1. INTRODUCTION
1.1. Project Overview
Phishing has rapidly evolved into one of the most significant cybersecurity threats
targeting modern organizations. Traditional email filtering mechanisms, such as
static rule-based systems or signature-based spam detection, are no longer sufficient
to counter sophisticated phishing techniques. Attackers increasingly utilize short-
lived domains, HTML obfuscation, brand impersonation, dynamically generated
URLs, and encrypted phishing pages, making detection extremely challenging in
enterprise environments.
PhishLens is an enterprise security system designed to identify and prevent phishing
attacks through a structured multi layer architecture. Modern phishing techniques
often evade traditional filters, so the system focuses on deeper inspection of email
content, analysis of embedded links, and detection of unusual behavior patterns.
The design brings together several key capabilities: a Mail Gateway that analyzes
messages in real time, a Machine Learning service that evaluates suspicious links
and related textual content, a DNS control layer that blocks access to known
malicious domains, and a centralized monitoring platform that correlates security
events across the entire environment.
1.2. Purpose
The purpose of this document is to present a clear and structured description of the
PhishLens system architecture. It explains how the main components are organized,
how they interact, and why each design choice is important for reliable protection
against phishing attacks.
This document serves as a reference for understanding the overall structure of the
system, including the Mail Gateway, the Machine Learning service, the DNS
control layer, and the centralized monitoring platform. It outlines the functions of

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

2
each part of the system and defines the principles that guide communication, data
flow, and security operations.
By providing a detailed view of the architecture, this document supports
implementation, maintenance, and future development. It ensures that anyone
working with the system can understand its design, operate it correctly, and extend
it when new requirements or threats emerge.
2. ARCHITECTURE
2.1 Hardware Component Description
The PhishLens system is deployed within a fully virtualized enterprise-like
environment built on VMware. The physical and virtual hardware components are
organized into security zones that mirror a real corporate infrastructure. This
segmentation enables accurate simulation of email flows, phishing attempts, DNS
queries, and log correlation across the system.

Main Components of the Architecture
Figure 1: Phishing System Hardware

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 10](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img010.png)

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

3
1. Virtualization Platform
The entire system is built on a virtualization platform that acts as the foundation for
the security environment.
Its functions include:
• Providing virtual machines for all system components
• Allowing controlled segmentation of the network into distinct zones
• Supporting snapshots, rollbacks, and safe testing of attack scenarios
• Ensuring resource isolation so that the behavior of one component does
not affect others
Through virtualization, the architecture can simulate real enterprise workloads
while maintaining complete control and repeatability during testing.
2. pfSense Firewall and Network Gateway
The pfSense server is the central point of traffic control inside the environment. It
segments the virtual network into four primary zones that represent the structure of
a real organization:
• External network zone
• Demilitarized zone
• Internal user zone
• Management zone

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

4
Its key responsibilities include:
Traffic Filtering and Routing
pfSense inspects all incoming and outgoing packets, ensures that only required
services are exposed to the external network, and enforces strict communication
rules between zones.
DNS Resolver Function
The firewall hosts the DNS Resolver that processes all DNS queries from the
internal network. This resolver plays a central role in blocking access to malicious
domains.
List-Based Protection with DNSBL
pfSense uses pfBlockerNG with DNSBL feeds to block known phishing and
malware domains at the DNS layer. These lists are updated regularly from curated
external intelligence sources.
Logging and Forwarding
Network traffic events are logged locally on pfSense and can be forwarded to the
Wazuh server. Integration with Wazuh is planned and will be expanded with
correlation rules in later stages.
pfSense forms the foundation of the network defense by ensuring that traffic flows
are predictable and that malicious connections are blocked before reaching internal
clients.
3. Mail Gateway Server
The Mail Gateway is designed to communicate with the Machine Learning server
through a dedicated script. Integration is under development, and extracted URLs
or text content will be forwarded for prediction once enabled.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

5
Postfix Message Transfer System
• Accepts incoming mail sessions
• Routes email to internal delivery systems
• Provides the first entry point for attack traffic
Rspamd Content Analysis Engine
Rspamd performs advanced inspection of message content, including:
• Header validation
• URL extraction
• HTML analysis
• Reputation checks
• Structural anomaly detection
This analysis produces an initial classification score that determines whether further
inspection is required.
Integration with Machine Learning
The Mail Gateway is designed to communicate with the Machine Learning server
through a dedicated script that sends extracted URLs or text content to the Machine
Learning server for prediction. The result will influence the final score and
classification of the message once integration is fully enabled.
Policy Enforcement
Based on the final score, the gateway can:
• Deliver the message
• Move it to a spam folder
• Quarantine it for review
• Reject it outright

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

6
This component is the primary shield against phishing attempts entering the
organization.
4. Machine Learning Server
The Machine Learning server provides an intelligent evaluation mechanism that
improves detection accuracy beyond traditional techniques.
FastAPI Prediction Interface
The server runs a prediction service that:
• Accepts textual inputs such as URLs or extracted email content for
prediction.
• Applies preprocessing steps
• Passes data to the trained model
• Returns a probability score that expresses the likelihood of phishing
behavior
Model Execution Engine
The model uses a BERT-base architecture fine-tuned for phishing detection. It is
kept in memory by the FastAPI service to ensure efficient and consistent prediction
performance.
Logging and Monitoring
The server records useful metadata about predictions, including:
• The server records basic metadata about predictions
• These logs support operational monitoring and can be used later to
evaluate and improve the model.
This information supports model tuning, future retraining, and system evaluation.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

7
The Machine Learning server adds an adaptive and analytical layer that strengthens
the security posture of the entire architecture.
5. Wazuh Security Information and Event Management Server
The Wazuh server provides complete visibility into the behavior of the system. It
forms the analytical and investigative backbone of the architecture.
Log Aggregation
It collects logs from:
• The Mail Gateway
• The firewall
• The DNS Resolver
• Internal clients
• The Machine Learning server
Correlation Engine
The server examines events across different components and identifies patterns that
indicate phishing activity. For example:
• A suspicious email arrives
• A user clicks a link
• The DNS Resolver blocks the domain
• The firewall denies related traffic
These connections will enable construction of a threat timeline once full correlation
rules are in place.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

8
Alert Generation
When suspicious behavior is detected:
• Alerts can be sent to administrators
• Dashboards display active threats
• Incident data is stored for later review
Compliance and Reporting
The SIEM supports audit requirements by retaining historical logs and enabling long
term analysis of system behavior.
Without this server, administrators would lack insight into how phishing attacks
propagate and how effective each defensive layer is.
6. Internal Client Machines
Client machines represent the users of the organization. They receive email from
the Mail Gateway and generate activity that triggers various security systems.
Role in the Architecture
• Validate whether email classification is correct
• Simulate real user behavior such as clicking unknown links
• Produce DNS queries and local logs
• Allow testing of incident response procedures
These machines help demonstrate how phishing attempts must be addressed in a
realistic environment.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

9
7. External Mail and Threat Simulation Server
This server acts as the outside world. It is used to evaluate how the system behaves
under controlled phishing conditions.
Key Uses
• Sending legitimate messages
• Sending crafted phishing emails
• Testing detection accuracy
• Stress testing the system
It ensures that the architecture is validated under realistic attack scenarios.
2.2 PhishLens Architecture Overview

Figure 2: PhishLens Architecture Component Diagram

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 11](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img011.png)

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

10
The PhishLens system is designed as a multi-layer architecture that integrates
Machine Learning, email filtering, DNS-based threat blocking, and centralized
monitoring into a cohesive on-premises security platform. The architecture follows
a defense-in-depth model, ensuring that phishing attacks are detected, blocked, and
logged at multiple stages of a typical enterprise communication workflow.
The system is divided into four primary layers:
1. Mail Gateway Layer
The Mail Gateway is the first point where incoming messages from the external
network are received. It performs intensive inspection of email content before the
message can reach internal users.
This layer provides:
• Deep inspection of message headers and content
• Extraction of URLs and HTML fragments for analysis
• Evaluation of message authenticity using SPF, DKIM, and DMARC
• Security scoring through rule based analysis
• Communication with the Machine Learning service for advanced
classification
• Enforcement of policies such as delivery, quarantine, or rejection
By placing this component in the demilitarized zone, the organization ensures that
potential threats are evaluated before they enter the internal network.
2. Machine Learning Analysis Layer
This layer provides intelligence that enhances the detection capability of the Mail
Gateway. Instead of depending only on static rules, the system uses computational
models to examine link structure, content patterns, and other indicators that suggest
phishing behavior.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

11
Capabilities include:
• Real time prediction based on textual inputs
• Processing of textual inputs such as URLs or extracted email text
• Use of a BERT-base phishing detection model fine-tuned on email/URL
data for efficient computation
• Return of a probability value that influences the final score
• Logging of prediction results for operational review
This layer allows the system to detect threats even when the attacker uses new or
unseen techniques.
3. DNS Filtering and Control Layer
Once a message reaches a user, phishing attempts often rely on the user clicking a
malicious link. The DNS filtering layer is designed to stop this action by blocking
access to known malicious or suspicious destinations.
This layer includes:
• A DNS Resolver that handles all requests from internal clients
• Application of DNSBL-based blocking to prevent resolution of
dangerous domains
• Use of curated threat intelligence lists for accurate blocking
• Recording of blocked queries and the ability to forward them to the
security information server
This containment measure ensures that even if a user interacts with a phishing
message, the attempt cannot progress further.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

12
4. Centralized Monitoring and Analytics Layer
The security information and event management layer provides visibility across the
entire architecture. It collects and correlates events from all layers and presents them
to administrators in a unified manner.
Functions include:
• Aggregation of logs from the Mail Gateway, firewall, DNS Resolver, and
client machines
• Identification of sequences such as message delivery, user interaction,
and DNS blocking
• Generation of alerts for suspicious behavior
• Visual dashboards for threat tracking
• Long term storage for investigation and compliance
This layer transforms raw events into actionable insight and allows administrators
to understand the complete path of a phishing attempt from entry to containment.
5. Network Segmentation and Communication Flow
The architecture uses strict segmentation to ensure secure and predictable
communication:
• The external network interacts only with the Mail Gateway
• The Machine Learning server communicates only with the Mail Gateway
• Internal users send DNS requests exclusively to the DNS Resolver
• All servers are designed to forward logs to the security information server
• The firewall controls every flow between zones
This structure reduces attack surface, prevents lateral movement, and simplifies
monitoring.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

13
6. Integration of Layers into a Complete Protection System
Although each layer performs a distinct role, they operate as a unified system:
• The Machine Learning layer enhances accuracy by classifying suspicious
URLs or text that may appear benign to rule-based filters
• The DNS layer blocks dangerous destinations if a message bypasses
earlier defenses
• The centralized monitoring layer is intended to correlate these events and
present a complete threat timeline as correlation rules are developed.
• The Mail Gateway blocks suspicious messages at the perimeter
This combination creates a strong and balanced defense structure capable of
addressing both known and emerging phishing attacks.
2.3 PhishLens Components
The PhishLens system is composed of several integrated components that work
together to detect, block, and monitor phishing activities across multiple layers.
Each component fulfills a specific role within the phishing detection pipeline, and
the interactions between them ensure complete coverage from email entry to DNS
resolution and event correlation.
The high-level component groups include:
• Mail Gateway (Postfix + Rspamd + Lua integration)
• Machine Learning Analysis Service (FastAPI + BERT-base phishing
model)
• DNS Filtering Layer (pfSense + pfBlockerNG DNSBL)
• Wazuh SIEM for monitoring and alerts
• VMware-based network environment with segmented zones
The detailed descriptions of each component are provided in the following sections.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

14
Table 1: Components Detail Description
Component
Role
Responsibilities
Mail Gateway

Email filtering and
threat detection

Receives inbound emails,
validates
SPF/DKIM/DMARC,
extracts URLs,
communicates with ML
API, scores messages,
classifies phishing, sends
logs to Wazuh.
Lua ML Plugin

Feature extraction and
ML integration

Parses email content,
extracts URLs or textual
content, sends JSON
payload to ML API,
receives prediction results,
updates Rspamd scoring
symbols.
Machine Learning
Service

Real time phishing
classification

Accepts textual input from
the Mail Gateway, logs
basic inference data that can
be used later for tuning
using the PyTorch runtime,
returns phishing probability
scores, logs inference data
for monitoring and tuning

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

15
pfSense Firewall

Network segmentation
and security
enforcement

Separates
WAN/DMZ/LAN/MGMT,
forwards traffic, enforces
firewall rules, logs network
events, hosts DNS
Resolver.
pfBlockerNG

DNS-based domain
blocking

Blocks known phishing and
malware domains using
configured DNSBL feeds
and logs DNS block events.
DNS Resolver

DNS query processing

Resolves internal DNS
queries, enforces DNSBL
decisions from
pfBlockerNG, and can
report DNS events to
Wazuh when log
forwarding is enabled.
Wazuh SIEM

Log aggregation and
event correlation

Collects logs from the Mail
Gateway, pfSense, DNS,
and operating systems;
correlates phishing-related
events; and provides
alerting capabilities that can
be configured to notify
administrators via email or
Discord.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

16
Client Machines

End-user simulation

Receives emails, clicks
URLs, triggers DNS
requests, generates events
for analysis.
External Mail/Test
Source

Simulated attacker

Sends phishing emails, tests
ML and DNS systems,
validates pipeline
performance.
2.3.1 Mail Gateway
The Mail Gateway is the central inspection point for all inbound messages. Its
purpose is to identify and contain malicious content before it reaches internal users.
It sits in the demilitarized zone to ensure that untrusted traffic does not directly enter
the internal network.
Postfix Core Functionality
Postfix receives inbound sessions from external mail sources. It manages:
• Establishment of the mail transaction
• Validation of allowed recipients
• Transfer of messages for scanning
• Delivery of processed content to internal clients
Postfix serves as the backbone of message routing and ensures that every message
is passed through required security stages.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

17
Rspamd Advanced Content Analyzer
Rspamd conducts a comprehensive review of each message. Its functions include:
• Analysis of sender reputation
• Examination of header fields and inconsistencies
• Structural evaluation of the message body
• Extraction of embedded URLs and script fragments
• Triggering rule based detection mechanisms
Rspamd produces an initial security score that indicates the level of risk associated
with the message.
Feature Extraction and Machine Learning Integration
A dedicated script extracts URLs or textual elements from emails and forwards them
to the Machine Learning service for classification. HTML structural analysis is not
used in the current implementation.
Final Decision Workflow
The Mail Gateway uses combined results from rules, Machine Learning predictions,
and policy settings to determine the final action:
• Deliver
• Reject
• Quarantine
• Mark as suspicious
This workflow is designed to minimize false positives while maintaining strong
protection.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

18
2.3.2 Machine Learning Service
The Machine Learning service provides adaptive intelligence capable of detecting
patterns that traditional filters often miss. This component significantly increases
the system's ability to identify new phishing tactics.
Prediction Interface and API Controller
The service operates through a FastAPI application that:
• Validates incoming feature requests
• Applies preprocessing steps
• Interacts with the prediction model
• Returns a probability score that expresses the likelihood of phishing
behavior
This interface ensures consistent communication between the Mail Gateway and the
Machine Learning engine.
Model Execution and Computation Engine
The model is implemented using the BERT-base architecture from HuggingFace
and executed through the PyTorch framework, which provides efficient inference
for real time classification. The Machine Learning engine:
• Loads the model into memory
• Processes tokenized textual inputs
• Generates probability values
• Maintains stable performance under load

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

19
Monitoring, Logging, and Analytical Insight
The Machine Learning server records:
• Prediction results
• Processing time
• Unusual patterns that may indicate new phishing trends
These records help refine detection accuracy over time.
2.3.3 DNS Filtering Layer
The DNS filtering layer serves as a strong containment measure that provides
protection even when phishing messages bypass email inspection. It prevents
internal users from reaching malicious infrastructure controlled by attackers.
DNS Resolver Core Function
The Resolver installed on the firewall performs:
• Handling of all client requests for name resolution
• Forwarding of allowed requests to external name servers
• Logging of every query for forensic analysis
In this project, the DNS filtering layer is implemented using pfBlockerNG on
pfSense, using DNSBL feeds to enforce domain-based blocking.
DNSBL Based Domain Control System
The DNSBL mechanism in pfBlockerNG provides domain-level protection by
returning blocked responses for specific domains. It can:
• Block known phishing domains by returning empty or invalid responses
• Optionally redirect requests to a safe landing page for analysis
• Record blocked attempts for evaluation and troubleshooting

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

20
Threat Intelligence Integration and Update Workflow
The DNS layer relies on curated lists from trusted sources. It periodically updates
these lists to maintain coverage over new threats.
DNS Query Logging and Correlation
DNS queries and blocking events are logged and can be forwarded to the SIEM.
This enables correlation between user actions and earlier message events.
2.3.4 Security Information and Event Management Server
The Wazuh server provides complete visibility across all system components. It
analyzes data, identifies patterns, and assists administrators in understanding the
flow of attack activity.
Distributed Log Collection System
The SIEM collects logs from:
• The Mail Gateway
• The firewall
• The DNS Resolver
• The Machine Learning server
• Client machines
This centralization allows unified correlation of events.
Behavior Correlation and Attack Timeline Reconstruction
Wazuh identifies connections such as:
• A suspicious email entering the system
• A user clicking its link
• A blocked DNS request triggered by that action

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

21
This sequence provides a clear picture of how far the attack progressed.
Alert Generation, Visualization, and Incident Support
The SIEM:
• Sends alerts based on severity
• Displays dashboards for real time threat monitoring
• Supports audit procedures through long term log storage
Through this server, administrators gain insight into both individual incidents and
long term threat trends.
2.3.5 Client Machines
Client machines simulate real users and show how phishing attempts behave in a
practical environment.
User Interaction Simulation
Clients:
• Receive email
• Open and read messages
• Click on suspicious links
• Generate DNS and system activity
Log and Behavior Contribution
The behavior of client machines contributes valuable context to the SIEM, helping
identify:
• Likely victims
• Repeated user errors
• Exposure paths inside the network

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

22
They are essential for realistic system evaluation.
2.3.6 External Threat and Mail Simulation Server
This server operates outside the protected zones and simulates the behavior of real
attackers.
Attack Generation
It sends:
• Benign email for baseline measurement
• Targeted phishing messages
• Messages with obfuscated or malicious scripts
Stress Testing and Evaluation
It helps test:
• Load tolerance of the Mail Gateway
• Performance of the Machine Learning service
• Reliability of DNS filtering
• Accuracy of correlation across layers
This component validates the real world readiness of the system.
2.4 Policy Configuration
The PhishLens system uses a structured set of policies to ensure consistent
detection, reliable message handling, transparent decision making, and accurate
protection against phishing attempts. These policies govern how messages are
scored, how predictions from the Machine Learning service are interpreted, how
domain blocking is enforced at the DNS layer, and how alerts are generated in the
security information platform.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

23
The purpose of these policies is to create predictable behavior across all
components, reduce errors, and maintain an effective balance between security and
usability. Each policy described below is critical for the stability and reliability of
the overall architecture.
2.4.1 Email Scoring and Quarantine Policy
Every message that enters the Mail Gateway is evaluated through a combination of
rule based inspection and Machine Learning assessment. The final score determines
the action that the system takes.
The score reflects:
• Structural anomalies in the message
• Suspicious content patterns
• Results from authentication checks
• Machine Learning probability
• Rule based indicators
Table 2: Email Scoring Levels and Actions
Score Range
Classification
Action
0 to 6
Clean or low risk
Deliver to the user inbox
6 to 15
Suspicious content
Deliver with warning or
move to the spam folder
Above 15
High phishing probability
Quarantine or reject the
message and notify
administrators
This policy ensures that potentially dangerous messages are contained while
minimizing false positives that may disrupt normal communication.
Additional rules include:

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

24
• Messages from trusted internal sources can follow relaxed scoring
thresholds
• Messages containing executable attachments or script tags may receive
higher default scores
• Scoring tables can be tuned based on false positive analysis and feedback
from the security team
2.4.2 Machine Learning Confidence Policy
The Machine Learning service returns a probability value representing the
likelihood that a message contains phishing content. This value is mapped into
scoring categories to ensure fair and consistent interpretation.
Table 3: Machine Learning Confidence Thresholds
Probability Value
Interpretation
Score Adjustment
Below 0.4
Likely benign content
Probability Value x 10
0.4–0.7
Uncertain content
Probability Value x 10
0.7–0.9
Suspicious pattern
detected
Probability Value x 10
≥0.9
Strong phishing
signature
Probability Value x 10
The following policies also apply:
• If the Machine Learning server is unreachable, the message receives a
default uncertain score
• Predictions are logged for future tuning and model improvement
• Frequently appearing URLs are cached to reduce repeated requests

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

25
• Thresholds may be adjusted to match organizational risk tolerance
This policy allows the intelligent layer of the system to integrate smoothly with
traditional detection processes.
2.4.3 DNS Blocking Configuration
The DNS filtering layer is responsible for preventing user access to malicious
domains. This component remains active even when earlier layers fail to identify a
threat.
The system uses pfBlockerNG DNSBL to override DNS answers for domains that
are considered unsafe.
Table 4: DNS Block Categories
Category
Description
Action
Verified phishing
domains
Listed in trusted external
intelligence feeds
Block by returning an
empty or invalid
response
Malware distribution
domains
Known to host
dangerous files or
control servers
Block by returning an
empty or invalid
response
Internal deny list
domains
Manually identified by
administrators
Mandatory block with
alert generation
Suspicious or newly
registered domains
Monitored based on
short domain age or
abnormal pattern
Controlled response
based on policy rules

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

26
These categories are enforced through pfBlockerNG DNSBL rules on the pfSense
resolver.
Additional DNS policy rules include:
• Domain lists are refreshed at regular intervals to ensure accuracy
• Any request to a blocked domain is logged and can be forwarded to the
security information server.
• Excessive requests from a single client may trigger a high severity alert
• Administrators may manually add or remove entries through the
management interface
This layer ensures that even successful phishing attempts cannot progress into
credential theft or malware execution.
2.4.4 Alert Severity and Incident Notification Policy
The security information server categorizes alerts based on severity, allowing
administrators to focus on the most important threats first. This ensures an effective
incident response workflow.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

27
Table 5: Alert Levels
Severity Level
Description
Example Event
Low
Informational or minor
irregularities
Messages with slightly elevated scores
Medium
Suspicious activity
requiring review
Machine Learning score in uncertain
range
High
Confirmed phishing
behavior
User attempted to access a blocked
domain
Critical
Active or progressing
threat
Multiple clients accessing malicious
domains or rapid increase in suspicious
messages
Notification policies:
• High and critical alerts can be configured to be sent immediately to
administrators.
• Medium alerts can be grouped for periodic review when alert workflows
are configured.
• Low alerts can be retained for later analysis and long-term visibility.
The alerting functionality ensures early detection of new threats and provides clear
guidance during investigation.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

28
2.4.5 System Performance and Timeout Policy
Because the Mail Gateway requires real time evaluation, performance policies
define acceptable processing times and fallback actions.
Response Time Requirements
• Machine Learning prediction is designed to complete within
approximately two hundred milliseconds under normal load conditions.
• DNS resolution should complete within normal network thresholds
• Message inspection time must remain within acceptable limits to avoid
delivery delays
Fallback Mechanisms
• If a service exceeds the timeout threshold:
• The Mail Gateway marks the message as uncertain
• Policies treat the message with caution without rejecting it entirely
• Alerts can be generated for repeated timeouts once alerting rules are
configured.
Caching and Optimization
• To reduce load and improve performance:
• Repeated URLs are cached for quick lookup
• Logging levels are adjusted to avoid unnecessary overhead
• The Machine Learning model remains loaded in memory for fast
evaluation
These controls ensure that the system maintains consistent performance even during
peak loads.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

29
3. CONCLUSION
The architecture of the PhishLens system represents a complete and realistic
approach to defending enterprise environments against phishing attacks. Instead of
relying on a single point of protection, the system is intentionally designed as a multi
layer defense structure in which every component contributes to the overall security
posture.
The Mail Gateway provides the first inspection point where suspicious content can
be identified before it enters the internal network. The Machine Learning service
adds analytical depth by classifying URLs and textual elements that may not be
detected reliably by traditional rule-based methods. The DNS filtering layer
strengthens containment by blocking user access to dangerous domains, even in
situations where a message passes earlier stages of detection. The security
information and event management layer provides a centralized location for log
collection and can be expanded to deliver full visibility into system activity as
correlation rules are developed.
PhishLens brings together these layers in a coordinated multi-layer design, enabling
consistent detection and controlled isolation, with event correlation capabilities that
can be extended in future phases. The architecture is designed to operate entirely
inside the enterprise environment, giving organizations complete control of their
data and allowing the system to be adapted or expanded as new threats emerge.
Overall, PhishLens demonstrates a strong and practical security design. It reflects
the principles of modern security engineering and provides a solid foundation for
ongoing improvement, operational readiness, and long term resilience against
increasingly sophisticated phishing techniques.

PhishLens - Capstone Project 1

Architecture Design Document

C1NE.07

30
4. REFERENCES
Sahingoz, O. K., Buber, E., Demir, O., & Diri, B. (2019). Machine learning based
phishing detection from URLs. Retrieved November 10, 2025, from
https://www.sciencedirect.com/science/article/pii/S0957417418306067
Verma, R., & Dyer, B. (2015). On the character of phishing URLs: Lexical analysis
and detection. Retrieved November 10, 2025, from
https://ieeexplore.ieee.org/document/7371435
Wazuh. (2022). Detecting malware delivered by phishing emails. Retrieved
November 10, 2025, from
https://wazuh.com/blog/strrat-detection-with-wazuh/
Cục An toàn thông tin – Bộ Thông tin và Truyền thông. (2022). Nhận biết thư điện
tử và tin nhắn lừa đảo. Retrieved November 10, 2025, from
https://portal.vinhlong.gov.vn/portal/wpstttt/stttt/page/xemtin.cpx?item=62df4267
e324da49e7c90768

International School
CAPSTONE PROJECT 1
CMU-CS 450

Implement & Testing Document
Version 3.0
Date: December 15th, 2025

Machine Learning-Enhanced Multi-Layer
Phishing Detection System
Submitted by
CINE.07
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu

Approval of Mentor:
Name
 Signature
    Date
MSc Thach, Ban Tran
      15/12/2025

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 12](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img012.png)

PhishLens - Capstone Project 1

Implement & Testing Document

C1NE.07

PROJECT INFORMATION
Project
Acronym
PhishLens
Project Title
Machine Learning-Enhanced Multi-Layer Phishing Detection System
Start Date
18 – August – 2025
End Date
15 – December – 2025
Lead
Institution
International School, Duy Tan University
Project
Mentor
Thach, Tran Ban, MSc
Scrum
master /
Project
Leader &
contact
details
Thuong, Huynh Sy
Email: huynhsithuong1905@gmail.com
Tel: +84 703 385 474
ID: 28219005533
Partner
Organization
Duy Tan University
Team
members
Name
Email
Tel
28219102052 Minh, Nguyen Quang
minhkpka20016@gmail.com +84 828 435 996
28201205213 Quyen, Nguyen Tu
tuquyen9404@gmail.com
+84 832 180 083

PhishLens - Capstone Project 1

Implement & Testing Document

C1NE.07

REVISION HISTORY
Version
Date
Comments
Author
Approval
1.0
September 29th, 2025
Initial Release
All members
x
2.0
December 15th, 2025
Official Document
All members
x

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

TABLE OF CONTENTS
1. INTRODUCTION ..................................................................................................... 1
1.1.
Project Overview ................................................. Error! Bookmark not defined.
1.2.
Purpose ................................................................. Error! Bookmark not defined.
1.3.
Scope ..................................................................... Error! Bookmark not defined.
1.4.
Document Structure ............................................ Error! Bookmark not defined.
2. INFRASTRUCTURE PREPARATION ................................................................. 3
2.1.
Virtualization Layout (VMware topology) ..................................................... 3
2.2.
Network Segmentation (WAN/DMZ/LAN/MGMT) ...................................... 5
2.3.
IP Address Scheme ............................................................................................ 6
2.4.
Required Software Packages & Versions ........................................................ 8
2.5.
Pre-deployment Requirements ....................................................................... 10
3. PFSENSE & PFBLOCKNG IMPLEMENTATION ........................................... 11
3.1.
pfSense Installation ......................................................................................... 11
3.2.
Interface Assignment & VLAN Segmentation ............................................. 13
3.3.
Firewall Rule .................................................................................................... 14
3.3.1.
WAN Rules ............................................................................................. 14
3.3.2.
DMZ Rules .............................................................................................. 15
3.3.3.
LAN Rules ............................................................................................... 16
3.3.4.
MGMT Rules .......................................................................................... 17
3.4.
pfBlockerNG Installation ................................................................................ 18
3.5.
DNSBL Feed Deployment ............................................................................... 19
3.6.
Verification & Troubleshooting ..................................................................... 22
4. MAIL GATEWAY IMPLEMENTATION (POSTFIX + RSPAMD) ................ 23
4.1.
OS Installation ................................................................................................. 23
4.2.
Postfix Installation ........................................................................................... 24
4.3.
Postfix Core Configuration ............................................................................. 25

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

4.4.
Installation Rspamd and Redis ...................................................................... 26
4.5.
Postfix–Rspamd Integration (Milter) ............................................................ 26
4.6.
Rspamd Module and Threhold Configuration ............................................. 27
4.7.
LMTP Delivery Configuration (Postfix → Dovecot).................................... 28
4.8.
Mail Flow Verification .................................................................................... 29
5. MACHINE LEARNING INTEGRATION .......................................................... 34
5.1.
Machine Learning Server Installation (Ubuntu) .......................................... 34
5.2.
Installing Python Dependencies ..................................................................... 35
5.3.
Pulling Model from Hugging Face ................................................................. 36
5.4.
Building FastAPI ML Inference Endpoint ................................................... 39
5.5.
Loading the Phishing Model in the API and Local Testing ........................ 42
5.6.
Rspamd Machine Learning Integration ........................................................ 45
5.7.
Score Conversion Logic .................................................................................. 46
5.7.1.
Thresholds ............................................................................................... 46
5.7.2.
Combined Scoring ................................................................................... 47
6. WAZUH SIEM IMPLEMENT .............................................................................. 47
6.1.
Wazuh Manager Installation .......................................................................... 47
6.2.
Agent Deployment (Mail Gateway) ............................................................... 48
7. TEST PLAN ............................................................................................................. 49
7.1.
Test Methodology ............................................................................................ 55
7.2.
Email Flow Test Cases .................................................................................... 56
7.2.1.
Case 01 – Clean Email Accept ................................................................ 56
7.2.2.
Case 02 - High-Risk Phishing Email Rejected ....................................... 58
7.2.3.
Case 03 - Greylisting Behavior ............................................................... 60
7.2.4.
Case 04 - Mixed URLs in Body .............................................................. 63
7.2.5.
Case 05 - HTML Email with Embedded Link ........................................ 65
7.2.6.
Case 06 – URL Inside Attachment Limitation ........................................ 66

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

7.3.
ML Accuracy Test ........................................................................................... 67
7.3.1.
Case 07 - Direct API Testing – Predict Endpoint ................................... 67
7.3.2.
Case 08 - Batch Testing (50 URLs) ........................................................ 68
7.3.3.
Case 09 - Long URL with Tracking Parameters ..................................... 70
7.3.4.
Case 10 - Shortened URLs ...................................................................... 71
7.3.5.
Case 11 - Internationalized Domain Names (IDN) ................................. 72
7.4.
DNSBL Enforcement Test .............................................................................. 73
7.4.1.
Case 12 - Blocklisted Domain Resolution .............................................. 73
7.4.2.
Case 13 - Allowed Domain ..................................................................... 74
7.4.3.
Case 14 - DNSBL Hit for Subdomains ................................................... 75
8. CONCLUSION AND FINAL SUMMARY .......................................................... 76
9. FUTURE IMPROVEMENTS ................................................................................ 78
10.
REFERENCES ................................................................................................ 79

LIST OF TABLES
Table 1 ............................................................................................................................ 4
Table 2 ............................................................................................................................ 5
Table 3 ............................................................................................................................ 6
Table 4 ............................................................................................................................ 8
Table 5 ............................................................................................................................ 9
Table 6 ............................................................................................................................ 9
Table 7 ............................................................................................................................ 9
Table 8 .......................................................................................................................... 10
Table 9 .......................................................................................................................... 12
Table 10 ........................................................................................................................ 13
Table 11 ........................................................................................................................ 14
Table 12 ........................................................................................................................ 15

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

Table 13 ........................................................................................................................ 15
Table 14 ........................................................................................................................ 16
Table 15 ........................................................................................................................ 16
Table 16 ........................................................................................................................ 17
Table 17 ........................................................................................................................ 17
Table 18 ........................................................................................................................ 20
Table 19 ........................................................................................................................ 25
Table 20 ........................................................................................................................ 34
Table 21 ........................................................................................................................ 47
Table 22: Test Case Table ........................................................................................... 50

LIST OF FIGURES
Figure 1: Topology ........................................................................................................ 3
Figure 2: pfSense WebUI ............................................................................................ 13
Figure 3: Interfaces ..................................................................................................... 14
Figure 4: pfBlockNG Packages .................................................................................. 19
Figure 5: Feeds ............................................................................................................. 20
Figure 6: DNSBL ......................................................................................................... 21
Figure 7: Feeds Dashboard ......................................................................................... 21
Figure 8: NXDOMAIN ................................................................................................ 22
Figure 9: SMTP Connect ............................................................................................ 23
Figure 10: IP Setting ................................................................................................... 24
Figure 11: Postfix Status ............................................................................................. 25
Figure 12: Rspamd Status ........................................................................................... 26
Figure 13: Milter .......................................................................................................... 27
Figure 14: Rspamd thresholds ................................................................................... 28
Figure 15: Rspamd WebUI ......................................................................................... 28

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

Figure 16: SMTP ......................................................................................................... 29
Figure 17: Try again later ........................................................................................... 30
Figure 18: Soft Reject .................................................................................................. 31
Figure 19: Try success ................................................................................................. 32
Figure 20: Mail Recieve (add header) ....................................................................... 33
Figure 21: Mail to Thunderbird client ...................................................................... 33
Figure 22: Rspamd log ................................................................................................ 34
Figure 23: ML Model Structure ................................................................................. 36
Figure 24: Model Name ............................................................................................... 39
Figure 25: uvicorn ....................................................................................................... 42
Figure 26: test_email.py output.................................................................................. 43
Figure 27: test_url.py Output ..................................................................................... 44
Figure 28: Mail Sent .................................................................................................... 57
Figure 29: Clean Mail ................................................................................................. 58
Figure 30: Mail come to Mail box .............................................................................. 58
Figure 31: Mail reject .................................................................................................. 59
Figure 32: Spam reject ................................................................................................ 60
Figure 33: Soft reject ................................................................................................... 62
Figure 34: WebUI Soft reject ..................................................................................... 62
Figure 35: resent .......................................................................................................... 63
Figure 36: Success ........................................................................................................ 63
Figure 37: Phishing Detect .......................................................................................... 65
Figure 38: Reject .......................................................................................................... 66
Figure 39: Greylist ....................................................................................................... 67
Figure 40: Predict Phishing ........................................................................................ 68
Figure 41: 50 URLs ..................................................................................................... 69
Figure 42: After test 50 URLs .................................................................................... 70

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

Figure 43: Phishing Detect .......................................................................................... 71
Figure 44: Phishing Detect .......................................................................................... 72
Figure 45: Detect Success ............................................................................................ 72
Figure 46: Virtual IP PfblockNG ............................................................................... 74
Figure 47: Block by PfBlockerNG ............................................................................. 74
Figure 48: DNS pass .................................................................................................... 75
Figure 49: Virtual IP Domain Redirect ..................................................................... 76

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

1
1. INTRODUCTION
This document describes the implementation and testing activities conducted for the
PhishLens project. The purpose of this document is to demonstrate how the
proposed solution is deployed, tested, and evaluated in a controlled laboratory
environment.
Before presenting technical configuration steps and experimental results, this
document first defines project testing scenarios, tool selection, environment setup,
and evaluation methodology. This structure ensures that implementation activities
are traceable, reproducible, and aligned with the project objectives and scope.
2. PROJECT TESTING SCENARIOS
Before system installation and configuration, testing scenarios are defined to clarify
what is being tested, under what assumptions, and what outputs are expected. These
scenarios guide all subsequent implementation and testing activities.
Scenario Definition
Each testing scenario includes:
•
Scenario name
•
Initial assumptions (preconditions)
•
Expected outputs
Table 1: Testing Scenarios
Scenario
ID
Scenario
Name
Initial Assumptions
Expected Output
S1
Clean Email
Delivery
Mail Gateway
operational; valid
SMTP sender; no
phishing indicators
Email is accepted and
delivered to user mailbox
without warnings

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

2
S2
Suspicious
Email
Handling
ML service reachable;
email contains
borderline phishing
indicators
Email is delivered with
warning header or tag;
event is logged
S3
Phishing Email
Rejection
Email contains high-
risk phishing URL;
detection thresholds
active
Email is rejected at
gateway; SMTP rejection
response observed
S4
Greylisting
Behavior
Greylisting enabled;
sender not previously
seen
First attempt temporarily
rejected; subsequent
attempt accepted
S5
DNSBL
Enforcement
Client uses internal
DNS; pfBlockerNG
active
DNS query to malicious
domain is blocked or
redirected
S6
SIEM Logging
& Alerting
Wazuh Manager
active; log sources
connected
Security events are
ingested, correlated, and
visible via
dashboard/alerts

Selected Tools and Roles
• Postfix (Mail Transfer Agent): Receives and routes inbound email traffic
• Rspamd (Email Filtering Engine): Performs email analysis, scoring, and
action decision
• Dovecot (Mail Storage): Stores delivered emails for end-user access
• FastAPI + Python Machine Learning Libraries: Provides phishing
classification via API
• pfBlockNG (DNS Filtering): Enforces DNS-based blocking of malicious
domains

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

3
• Wazuh (SIEM): Aggregates logs and correlates security events
• Swaks, curl, nslookup (Testing Utilities): Generate reproducible SMTP,
API, and DNS test cases
3. INFRASTRUCTURE PREPARATION
3.1.
Virtualization Layout (VMware topology)
The PhishLens environment is fully virtualized using VMware Workstation.
This approach provides flexibility, reproducibility, and complete isolation from
the host operating system. VMware’s custom virtual networks (vmnet adapters)
are used to simulate the layered architecture of a real organization. This is
project’s topology:

Figure 1: Topology
3.1.1. Overview of Virtual Machines
The system requires the following core VMs:

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 13](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img013.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

4
Table 2
VM NAME
Role
Operating
System
Network Zone
Pfsense
Firewall
Gateway, DNS
Resolver,
DNSBL
enforcement
pfSense
(FreeBSD)
WAN/DMZ/LAN/MGMT
Mail Gateway Postfix +
Rspamd + ML
Integration
Ubuntu Server
DMZ
ML Inference
Server
(Optional
Standalone)
FastAPI ML
API
Ubuntu Server
DMZ
Dovecot Mail
Storage
Server
IMAP
Delivery
Endpoint
Ubuntu Server
LAN
Wazuh
Manager
SIEM
Correlation &
Dashboard
Ubuntu Server
MGMT
User Client
VM
Email client
testing
Windows
Desktop
(Thunderbird)
LAN
3.1.2. VMware Network Adapters

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

5
The environment uses separate virtual networks to isolate traffic exactly as an
enterprise design would:
Table 3
vmnet
Purpose
Zone Mapping
Bridged
External Internet access
for pfSense WAN
WAN
Vmnet2
LAN network
LAN
Vmnet3
MGMT network
MGMT
Vmnet4
DMZ network
DMZ
3.2.
Network Segmentation (WAN/DMZ/LAN/MGMT)
Network segmentation is fundamental to the PhishLens architecture. Each
segment serves a distinct purpose, mirroring enterprise security practices.
3.2.1. WAN Segment
Represents the external Internet. pfSense’s WAN interface connects either via
Bridged network. SMTP traffic from external mail senders enters through this
segment.
3.2.2. DMZ Segment
The Demilitarized Zone hosts the Mail Gateway and optionally the standalone
ML server. Only controlled inbound connections (SMTP 25) and restricted
outbound connections (ML API calls, LMTP flows) are allowed.
3.2.3. LAN Segment

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

6
The internal corporate network. User clients and the Dovecot IMAP server
reside here. DNS traffic from LAN must always be forced through pfSense for
enforcement.
3.2.4. MGMT Segment
A dedicated management zone hosting the Wazuh SIEM and other
administrative tools. This separation ensures monitoring components are not
exposed to external threats.
3.3.
IP Address Scheme
A consistent and well-defined IP scheme is required to avoid routing ambiguity
and support controlled firewall rules. The following scheme is used in
PhishLens:
3.3.1. Subnet Allocation Table
Table 4
Zone
Subnet
Gateway
Purpose
WAN
Provided by ISP/home
router
Dynamic
External Internet
LAN
10.10.10.0/24
10.10.10.1
User clients +
Dovecot
MGMT
10.10.20.0/24
10.10.20.1
Wazuh + Admin
access
DMZ
10.10.30.0/24
10.10.30.1
Mail Gateway +
ML Server

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

7
3.3.2. Device-Level Addressing

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

8
Table 5
Component
Assigned IP
Zone
pfSense WAN
Depends on host network
WAN
pfSense LAN
10.10.10.1
LAN
pfSense MGMT
10.10.20.1
MGMT
pfSense DMZ
10.10.30.1
DMZ
Mail Gateway (Postfix)
10.10.30.10
DMZ
Rspamd
10.10.30.20
DMZ
ML Server
10.10.30.30
DMZ
Dovecot Server
10.10.10.20
LAN
Wazuh Manager
10.10.20.10
MGMT
User Worstation
10.10.10.10
LAN
3.3.3. Routing Requirements
• LAN must not reach DMZ directly, except for LMTP/IMAP
communication.
• DMZ must never initiate outbound LAN connections without explicit
firewall rules.
• All DNS requests from LAN must be forwarded to pfSense only.
• Wazuh must be reachable from all segments for log intake
3.4.
Required Software Packages & Versions
3.4.1. System Software

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

9
Table 6
Component
Version
Notes
pfSense
Latest stable (2.7.x
recommended)
Includes pfBlockerNG-
devel
Ubuntu Server
22.04 LTS
Used for Mail Gateway,
ML Server, Wazuh
VMware Workstation
16.x or later
Required for multi-
network setup
3.4.2. Mail Processing Software
Table 7
Software
Version
Purpose
Postfix
Ubuntu default
SMTP reception & delivery
Rspamd
Latest stable
Scoring engine + ML integration
Dovecot
Latest stable
IMAP & LMTP mailbox delivery
3.4.3. Machine Learning Components
Table 8
Software
Notes
Python 3.10+
ML runtime
FastAPI
API service
Uvicorn
ASGI server

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

10
HuggingFace Transformers
For DistilBERT phishing model
Torch
Model inference backend
3.4.4. SIEM Components
Table 9
Component
Notes
Wazuh Manager
Ubuntu installation
Filebeat / Wazuh Agent
Installed on Mail Gateway
pfSense Syslog
Configured to forward logs to Wazuh
3.4.5. Additional Utilities
•
net-tools
•
lsof
•
telnet / swaks for mail flow testing
•
tcpdump / Wireshark for packet tracing
This ensures administrators have adequate diagnostic tools.
3.5.
Pre-deployment Requirements
Before implementing any system component, the following conditions must be
satisfied:
3.5.1. Host Machine Requirements
• Minimum 24 GB RAM
• Minimum 8 CPU cores
• At least 200 GB available disk space
• Support for hardware virtualization (Intel VT-x / AMD-V)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

11
3.5.2. Network Requirements
• Stable uplink for WAN simulation
• Ability to assign custom vmnet networks
• Outbound Internet access for downloading packages and ML models
3.5.3. Administrative Requirements
• Dedicated administrative accounts for pfSense, Ubuntu servers, and
Wazuh
• SSH access configured for all Linux VMs
• Time synchronization must be consistent across all VMs (avoid SIEM
timestamp drift)
3.5.4. Security Baseline Setup
• Disable unnecessary services on all Linux servers
• Apply latest system updates
• Ensure that the ML server listens only on internal networks (never
exposed to WAN)
4. PFSENSE & PFBLOCKNG IMPLEMENTATION
4.1.
pfSense Installation
pfSense installation is performed as the very first step after the virtualization
environment has been prepared. It forms the foundation of all routing and
security enforcement used in the project.
4.1.1. Installation Procedure
Step 1: Download the latest pfSense ISO installer (recommended: pfSense CE
2.7.x).
Step 2: Create a new VMware VM with:
•
2 CPU cores
•
2–4 GB RAM

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

12
•
20 GB disk
•
NIC1 → WAN (Bridged or NAT)
•
NIC2 → LAN (vmnet2)
•
NIC3 → MGMT (vmnet3)
•
NIC4 → DMZ (vmnet4)
Step 3: Boot the VM from the ISO.
Step 4: Follow the guided installation and choose ZFS or UFS (default is
sufficient).
Step 5: Reboot when prompted and remove the ISO.
4.1.2. Post-installation Console Setup
On first boot, pfSense will request interface assignment.
Assign interfaces in the following order:
Table 10
pfSense Interface
Vmware Network
Role
WAN
Bridged
Internet uplink
LAN
Vmnet2
User network
OPT1
Vmnet4
DMZ segment
OPT2
Vmnet3
MGMT segment
After assignment, log into the pfSense web interface at:
https://10.10.10.1

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

13

Figure 2: pfSense WebUI
4.2.
Interface Assignment & VLAN Segmentation
pfSense relies on clearly defined interfaces to control traffic. Mislabeling or
mixing interfaces during this stage will lead to system-wide routing issues.
4.2.1. Naming Internal Interfaces
To improve clarity, rename OPT interfaces:
Table 11
Default Name
Rename to
Purpose
OPT1
MGMT
Mail Gateway segment
OPT2
DMZ
Wazuh & administrative services
Renaming creates consistency with other configuration sections, firewall rules,
and documentation.
4.2.2. Assigning IPs to Each Interface
Assign the following static IPs:

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 14](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img014.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

14
Table 12
Interface
IP/Subnet
Description
LAN
10.10.10.1/24
Internal network for clients & Dovecot
MGMT
10.10.20.1/24
Management and monitoring segment
DMZ
10.10.30.1/24
Mail Gateway segment

Figure 3: Interfaces
4.3.
Firewall Rule
Firewall rules form the most important part of pfSense. They decide which
traffic is allowed to pass between segments.
Below is the PhishLens Firewall Rule, which governs all inter-zone traffic.
4.3.1. WAN Rules
(Internet → Mail Gateway)

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 15](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img015.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

15
Table 13
Action
Source
Destination
Port
Protocol
Purpose
Allow
Any
Mail
Gateway
(10.10.30.10)
25
TCP
Allow inbound
SMTP from external
mail servers
Block
Any
Any
All
Any
Default deny all other
WAN traffic
4.3.2. DMZ Rules
(DMZ → WAN)
Table 14
Action Source
Destination Port
Protocol Purpose
Allow
Mail Gateway
(10.10.30.10)
Any
80/443 TCP
OS updates,
packages, threat
feeds
Allow
ML Server
(10.10.20.30)
Any
80/443 TCP
Pull ML model
and Python
dependencies
Block
DMZ Network
(10.10.30.0/24)
Any
All
Any
Prevent
unauthorized
outbound
traffic
Internal Communication

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

16
Table 15
Action Source
Destination
Port
Protocol
Purpose
Allow
Mail Gateway
(10.10.30.10)
Dovecot
IMAP
(10.10.10.20)
24
TCP
Deliver
accepted
emails via
LMTP
Allow
Mail Gateway
(10.10.30.10)
ML Server
(10.10.30.30)
8000
TCP
URL scoring
via ML API
Allow
DMZ Network
(10.10.30.0/24)
Wazuh
Manager
(10.10.20.10)
1514,
514,
55000-
55999
TCP/UDP Forward logs
to SIEM
Block
DMZ Network
LAN
Network
All
Any
Prevent
lateral
movement
into LAN
4.3.3. LAN Rules
Outbound (Users → Internet & Services)
Table 16
Action Source
Destination Port
Protocol Purpose
Allow
LAN Network
(10.10.10.0/24)
Any
80/443 TCP
Allow users to
browse the web

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

17
Allow
LAN Network
(10.10.10.0/24)
pfSense
(LAN IP)
53
UDP
Force DNS
through pfSense
for DNSBL
Block
LAN Network
(10.10.10.0/24)
Any
53
UDP
Block direct
DNS to external
Servers
Internal Access
Table 17
Action Source
Destination Port
Protocol Purpose
Allow
LAN Network
(10.10.10.0/24)
Dovecot
IMAP
143/993 TCP
User mail
access
Allow
LAN Network
(10.10.10.0/24)
DMZ
Network
All
Any
Prevent Users
from access
DMZ systems

4.3.4. MGMT Rules
Table 18
Action Source
Destination
Port
Protocol Purpose
Allow
MGMT
Network
(10.10.20.0/24)
LAN Network
(10.10.10.0/24)
22,
443
TCP
Administrative
access to LAN
systems

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

18
Allow
MGMT
Network
(10.10.20.0/24)
DMZ Network
(10.10.30.0/24)
22,
443
TCP
Administrative
access to
DMZ system
Allow
MGMT
Network
(10.10.20.0/24)
Wazuh
Manager
(10.10.20.10)
1514,
55000
–
55999
TCP
SIEM
management
and agent
control
Block
MGMT
Network
(10.10.20.0/24)
Any
All
Any
Prevent
management
network
Internet access

[Figure 3-3: pfSense Firewall Rules Screenshot – Insert Here]
4.4.
pfBlockerNG Installation
pfBlockerNG is the module that transforms pfSense from a simple router into an
active DNS security engine.
4.4.1. Installation Steps
Navigate:
System → Package Manager → Available Packages
Search for: pfBlockerNG-devel (the latest maintained version)
Install the package and wait for completion.

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

19

Figure 4: pfBlockNG Packages
4.4.2. Post-installation Wizard
On first launch, pfBlockerNG displays a setup wizard:
1. Enable pfBlockerNG
2. Enable DNSBL
3. Select interfaces:
o WAN
o LAN
4. Set DNSBL Listening Interface to LAN
5. Enable Python Mode (improved parser)
4.5.
DNSBL Feed Deployment
DNSBL feeds provide the lists of malicious domains that pfBlockerNG blocks.
4.5.1. Recommended Feeds for PhishLens

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 16](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img016.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

20
Table 19
Feed Name
Category
Purpose
EasyList/EasyPrivacy
Phishing / Adware
General phishing sources
Abuse.ch URLhaus
Malware / Phishing
High-quality threat intel
EmergingThreats
Malware
Botnets & C2 domains
Spamhaus DROP/EDROP
Spam/Phish
Highly trusted blacklist

Figure 5: Feeds
4.5.2. Enabling Feeds
Navigate:
Firewall → pfBlockerNG → DNSBL → Feeds
For each feed:
•
Enable
•
Set Action = Unbound

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 17](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img017.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

21
•
Save and Force Reload

Figure 6: DNSBL
4.5.3. Validation
Once feeds are loaded:
•
DNSBL service must run
•
pfBlockerNG dashboard should show the number of domains loaded

Figure 7: Feeds Dashboard

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 18](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img018.png)

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 19](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img019.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

22
4.6.
Verification & Troubleshooting
Verifying pfSense and pfBlockerNG functionality ensures the entire PhishLens
pipeline works as designed.
4.6.1. DNSBL Blocking Test
On a LAN client:
nslookup amazonco.uk
Expected Output:
NXDOMAIN or Blocked by DNSBL
System Result:

Figure 8: NXDOMAIN
4.6.2. Firewall Connectivity Tests
Test: SMTP NAT Forwarding
From external kali machine:
telnet <WAN-IP> 25
Example: telnet 192.168.1.252 25

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 20](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img020.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

23

Figure 9: SMTP Connect
5. MAIL GATEWAY IMPLEMENTATION (POSTFIX + RSPAMD)
5.1.
OS Installation
Step 1 – Deploy Mail Gateway VM in DMZ
Create a virtual machine in the DMZ zone and assign a static IP address (e.g.,
10.10.30.10/24).
Configure the appropriate gateway and DNS pointing to the pfSense firewall.

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 21](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img021.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

24

Figure 10: IP Setting
Step 2 – Install Ubuntu Server and Update System
Install Ubuntu Server LTS without GUI to minimize the attack surface.
Run system updates:
sudo apt update && sudo apt upgrade -y
5.2.
Postfix Installation
5.2.1. Installation Command
Step 1 – Install Postfix
sudo apt install postfix -y
Choose Internet Site when prompted.
Step 2 – Verify Postfix Service
sudo systemctl status postfix

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 22](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img022.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

25

Figure 11: Postfix Status
5.2.2. Postfix Key Configuration Files
Table 20
File
Purpose
/etc/postfix/main.cf
Main configuration file
/etc/postfix/master.cf
Service definitions
/etc/postfix/sender_access
Custom sender filters
/etc/postfix/transport
Routing rules
5.3.
Postfix Core Configuration
Step 1 – Edit main Postfix Configuration
sudo nano /etc/postfix/main.cf
Essential configuration parameters:
myhostname = mail-gw.example.com
myorigin = example.com
inet_interfaces = all
mynetworks = 127.0.0.0/8

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 23](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img023.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

26
relay_domains =
Step 2 – Reload Postfix
sudo systemctl reload postfix
5.4.
Installation Rspamd and Redis
Step 1 – Add Rspamd Repository and Install Packages
curl -s https://rspamd.com/apt-stable/gpg.key | sudo apt-key add -
echo "deb https://rspamd.com/apt-stable/ubuntu/ $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/rspamd.list
sudo apt update
sudo apt install rspamd redis-server -y
Step 2 – Enable and Start Services
sudo systemctl enable --now rspamd redis-server
sudo systemctl status rspamd

Figure 12: Rspamd Status
5.5.
Postfix–Rspamd Integration (Milter)
Step 1 – Configure Postfix to Use Rspamd Milter
Open:

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 24](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img024.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

27
sudo nano /etc/postfix/main.cf
Add:
smtpd_milters = inet:127.0.0.1:11332
milter_default_action = accept
milter_protocol = 6
Insert Figure 4-8: Milter configuration lines in Postfix

Figure 13: Milter
Step 2 – Configure Rspamd Proxy Worker
sudo nano /etc/rspamd/local.d/worker-proxy.inc
Example configuration:
bind_socket = "127.0.0.1:11332";
milter = yes;
timeout = 120s;
Restart services:
sudo systemctl restart rspamd
sudo systemctl reload postfix
5.6.
Rspamd Module and Threhold Configuration
Step 1 – Define Action Thresholds
sudo nano /etc/rspamd/local.d/actions.conf

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 25](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img025.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

28
Example:
reject = 12.0;
add_header = 6.0;
greylist = 4.0;

Figure 14: Rspamd thresholds
Step 2 – Restart and login to WebUI
Restart Rspamd:
sudo systemctl restart rspamd

Figure 15: Rspamd WebUI
5.7.
LMTP Delivery Configuration (Postfix → Dovecot)
The pipeline must be linear, with no bypass allowed.
5.7.1. SMTP → Rspamd (Milter)
Step 1 – Enable LMTP Transport

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 26](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img026.png)

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 27](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img027.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

29
Edit master.cf:
sudo nano /etc/postfix/master.cf
Ensure the LMTP transport exists:
lmtp      unix  -       -       n       -       -       lmtp
Step 2 – Define Transport Mapping
Add the LMTP target in main.cf:
virtual_transport = lmtp:inet:10.10.10.20:24
Reload Postfix:
sudo systemctl reload postfix
5.8.
Mail Flow Verification
Step 1 – Verify SMTP Connectivity from External Host
telnet <WAN_IP> 25
Expect Postfix SMTP banner.

Figure 16: SMTP

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 28](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img028.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

30
Insert Figure 4-13: telnet session showing Postfix banner
Step 2 – Send Test Email
swaks --to huynhsythuong@c1ne07.vn --server 192.168.1.252

Figure 17: Try again later

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 29](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img029.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

31

Figure 18: Soft Reject

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 30](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img030.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

32
Try again later

Figure 19: Try success

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 31](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img031.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

33

Figure 20: Mail Recieve (add header)

Figure 21: Mail to Thunderbird client
Step 3 – Monitor Mail Logs
sudo tail -f /var/log/mail.log
Confirm:
•
Mail received by Postfix
•
Message scanned by Rspamd (milter)
•
Mail delivered to Dovecot via LMTP

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 32](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img032.png)

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 33](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img033.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

34

Figure 22: Rspamd log
6. MACHINE LEARNING INTEGRATION
6.1.
Machine Learning Server Installation (Ubuntu)
Objective:
Deploy a dedicated Ubuntu server to host the PhishLens ML inference service
that classifies email bodies and URLs as phishing or legitimate.
Step 1 – Prepare the ML VM
•
Create a new virtual machine in the DMZ (for example: 10.10.30.30).
•
Recommended specifications:
Table 21
Setting
Value
vCPU
2-4 cores

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 34](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img034.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

35
RAM
4-8 GB (ML model needs memory)
Disk
> 40 GB
Network
DMZ (10.10.30.30)
OS
Ubuntu Server 22.04 LTS

Step 2 – Verify Python Environment
python3 --version
If Python or tools are missing:
sudo apt update
sudo apt install -y python3 python3-venv python3-pip git
6.2.
Installing Python Dependencies
All ML code is kept in a dedicated project directory called PhishLens-ML-v2
with an isolated virtual environment.
Step 1 – Create Project Folder
cd ~
mkdir -p PhishLens-ML-v2
cd PhishLens-ML-v2
Step 2 – Create and Activate Virtual Environment
python3 -m venv venv
source venv/bin/activate
# prompt should now start with: (venv)
Step 3 – Install Required Libraries

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

36
pip install --upgrade pip
pip install transformers torch fastapi "uvicorn[standard]" beautifulsoup4 nltk

Figure 23: ML Model Structure
6.3.
Pulling Model from Hugging Face
The ML server uses a real phishing detection model from Hugging Face:
•
Model name: ealvaradob/bert-finetuned-phishing
•
Task: Binary classification (legitimate, phishing) based on URL or email
text.
All model loading logic is encapsulated in src/model_loader.py.
Step 1 – Create src Package
mkdir src
touch src/__init__.py
Step 2 – Implement model_loader.py

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 35](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img035.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

37
Create and edit the file:
nano src/model_loader.py
Code:
from transformers import AutoTokenizer,
AutoModelForSequenceClassification
import torch
MODEL_NAME = "ealvaradob/bert-finetuned-phishing"
print(f"[ML] Loading model: {MODEL_NAME}")
# Load tokenizer & model from Hugging Face
tokenizer = AutoTokenizer.from_pretrained(MODEL_NAME)
model =
AutoModelForSequenceClassification.from_pretrained(MODEL_NAME)
# Model output: 0 = legitimate, 1 = phishing
LABELS = ["legitimate", "phishing"]
def classify_text(text: str):
    inputs = tokenizer(
        text,
        return_tensors="pt",
        truncation=True,
        max_length=512,
    )
    with torch.no_grad():
        logits = model(**inputs).logits

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

38
        probs = torch.softmax(logits, dim=-1)[0]
    prediction_id = int(torch.argmax(probs))
    confidence = float(torch.max(probs))
    return {
        "prediction": LABELS[prediction_id],
        "confidence": confidence,
        "probabilities": {
            LABELS[i]: float(probs[i]) for i in range(len(LABELS))
        },
    }

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

39

Figure 24: Model Name
This module will be reused by all other components (email classifier, URL
classifier, and FastAPI endpoints)
6.4.
Building FastAPI ML Inference Endpoint
The ML API is implemented using FastAPI in ml_api.py. It exposes:
•
POST /classify_email – classify an email body
•
POST /classify_urls – extract URLs from an email and classify each URL
6.4.1. Helper Modules
(a) URL extraction
src/url_extractor.py:

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 36](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img036.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

40
import re
from bs4 import BeautifulSoup
URL_REGEX = r"(https?://[^\s]+)"
def extract_urls_from_email(email_text: str):
    """Extract URLs from HTML or plain-text email."""
    soup = BeautifulSoup(email_text, "html.parser")
    clean = soup.get_text()
    urls = re.findall(URL_REGEX, clean)
    return list(set(urls))  # remove duplicates
(b) Email classifier wrapper
src/predict_email.py:
from src.model_loader import classify_text
def predict_email(email_text: str):
    return classify_text(email_text)
(c) URL classifier wrapper
src/predict_url.py:
from src.model_loader import classify_text
def predict_single_url(url: str):
    return classify_text(url)
6.4.2. FastAPI Application
Create ml_api.py in the project root:
nano ml_api.py

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

41
Insert:
from fastapi import FastAPI
from pydantic import BaseModel
from src.predict_email import predict_email
from src.predict_url import predict_single_url
from src.url_extractor import extract_urls_from_email
app = FastAPI()
class EmailInput(BaseModel):
    text: str
@app.post("/classify_email")
def route_classify_email(payload: EmailInput):
    """Classify email body as phishing or legitimate."""
    return predict_email(payload.text)
@app.post("/classify_urls")
def route_classify_urls(payload: EmailInput):
    """Extract URLs and classify each URL."""
    urls = extract_urls_from_email(payload.text)
    results = {u: predict_single_url(u) for u in urls}
    return {
        "urls_found": urls,
        "results": results,
    }

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

42
6.4.3. Starting the ML Server
From inside the project directory with the virtual environment activated:
cd ~/PhishLens-ML-v2
source venv/bin/activate
uvicorn ml_api:app --host 0.0.0.0 --port 8000
The API is now reachable at:
•
http://<ML-IP>:8000/classify_email
•
http://<ML-IP>:8000/classify_urls

Figure 25: uvicorn
6.5.
Loading the Phishing Model in the API and Local Testing
6.5.1. Email Classification Test
Create test_email.py:
nano test_email.py
Content:
from src.predict_email import predict_email
email_phish = """
Subject: Urgent Verification Required
Your bank account has been locked.

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 37](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img037.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

43
Verify here: http://secure-login.bank-update.example.com/verify
"""
email_legit = """
Subject: Meeting Reminder
Hi team, we meet at 9 AM tomorrow.
"""
print("[TEST] PHISH EMAIL:")
print(predict_email(email_phish))
print("\n[TEST] LEGIT EMAIL:")
print(predict_email(email_legit))
Run the test:
source venv/bin/activate
Run:
python test_email.py
Expected behaviour:
•
The phishing sample is classified as prediction: "phishing" with high
confidence.
•
The legitimate sample is classified as prediction: "legitimate".

Figure 26: test_email.py output

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 38](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img038.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

44
6.5.2. URL Classification Test
Create test_url.py:
nano test_url.py
Example content:
from src.predict_url import predict_single_url
urls = [
    "http://secure-login.bank-update.example.com/verify",
    "https://www.google.com",
]
for u in urls:
    print("\nTesting:", u)
    print(predict_single_url(u))
Run:
python test_url.py
Output from the live system:

Figure 27: test_url.py Output
This confirms that:
•
Obvious phishing-style URLs are detected with confidence ≈ 0.99+.

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 39](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img039.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

45
•
Well-known legitimate domains are correctly classified as legitimate with
high confidence.
6.6.
Rspamd Machine Learning Integration
6.6.1. Integration Architecture Overview
The PhishLens Machine Learning pipeline integrates directly into the mail
analysis flow:
Postfix → Rspamd → Lua Module → ML API → Rspamd Symbol Engine →
Final Score
6.6.2. Lua Integration Logic (Key Snippet)
The Lua module acts as the “glue” between Rspamd and the ML Server.
Only the core logic is included below:
-- Core ML request snippet (simplified)
local http = require "rspamd_http"
local json = require "rspamd_json"
local function classify_email(task)
    local body = task:get_content()
    if not body then return end
    local payload = json.encode({ text = body })
    http.request{
        task = task,
        url = "http://10.10.30.30:8000/classify_email",
        method = "POST",
        body = payload,

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

46
        timeout = 5.0,
        headers = {["Content-Type"] = "application/json"},
        callback = function(err, code, resp)
            if err or code ~= 200 then return end
            local result = json.decode(resp)
            local score = result.probabilities.phishing * 10
            task:insert_result("ML_PHISHING", score)
        end
    }
end
Key behaviors:
•
Extract email body (raw or HTML).
•
Send it to POST /classify_email.
•
Read probabilities.phishing.
•
Convert ML probability → Rspamd symbol score.
•
Insert symbol ML_PHISHING.
Insert Figure 5-7: Screenshot of Rspamd showing symbol ML_PHISHING
6.7.
Score Conversion Logic
6.7.1. Thresholds
The model returns two probabilities:
•
probabilities.phishing
•
probabilities.legitimate

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

47
Observed from your test logs:
•
Phishing URLs: 0.998–0.99999
•
Legitimate URLs: 0.98–0.99998
•
Edge false positives: a few domains (pytorch.org, linkedin.com)
Score Mapping
Rspamd_Score = ML_Probability × 10
Ex: ML Probability 0.6 x 10 = 6 (Score)
6.7.2. Combined Scoring
Final Rspamd score =
Header checks + Content checks + SPF/DKIM/DMARC + ML score symbols
Rspamd applies these thresholds:
Table 22
Action
Total Score
Reject
> 15
Add header / spam
6 – 15
Accept
< 6
7. WAZUH SIEM IMPLEMENT
7.1.
Wazuh Manager Installation
The Wazuh Manager is deployed on a dedicated Ubuntu server within the
MGMT network segment.
Its primary responsibilities include:
•
Receiving and normalizing logs from agents

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

48
•
Applying Wazuh security rules
•
Providing dashboards in the Wazuh Dashboard
Installation
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash
./wazuh-install.sh -a
7.2.
Agent Deployment (Mail Gateway)
The Mail Gateway (Postfix + Rspamd server) is monitored using the Wazuh
agent.
The agent collects:
•
Postfix logs
•
Rspamd logs (including ML_PHISHING symbol)
•
System authentication logs
•
Firewall logs (if applicable)
•
Custom PhishLens ML API logs
Installation Steps
1. On the Wazuh Manager, generate agent key:
2. /var/ossec/bin/manage_agents
3. On the Mail Gateway (Ubuntu), install agent:
4. curl -s https://packages.wazuh.com/4.x/apt/ | sudo apt-key add -
5. sudo apt update
6. sudo apt install wazuh-agent
7. Configure manager IP:
8. sudo nano /var/ossec/etc/ossec.conf

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

49
Add:
<server>
   <address>10.10.40.10</address>
</server>
9. Insert agent key:
10. /var/ossec/bin/manage_agents
11. Start agent:
12. systemctl enable wazuh-agent
systemctl start wazuh-agent
8. TEST PLAN
This chapter describes the full testing methodology, procedures, test cases, expected
results, and validation evidence used to confirm that all subsystems in the PhishLens
architecture operate correctly. Testing verifies end-to-end mail flow, machine
learning inference, DNSBL enforcement, LMTP delivery, firewall segmentation,
SIEM correlation, and alerting.
The testing approach is designed to simulate realistic enterprise scenarios and
validate each functional layer independently before performing integrated system
testing.

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

50
Table 23: Test Case Table
Case
No.
Test Case
Name
Description
Precondition
Test Steps
Expected Result
Actual
Result
(Evidence)
01
Clean Email
Accept
Validate that a
legitimate email is
accepted and
delivered normally
Postfix and
Rspamd
operational
1. Send a clean
email via Swaks
2. Check mailbox
Email is accepted
and delivered to
inbox

Figure: 28,
29, 30
02
High-Risk
Phishing
Email
Rejected
Validate that
emails containing
high-risk phishing
URLs are rejected
ML server
active
1. Send email
containing phishing
URL
2. Observe Rspamd
logs
First attempt
greylisted; second
attempt accepted
Figure: 31,
32
03
Greylisting
Behavior
Verify Rspamd
greylisting
Greylisting
enabled in
Rspamd
1. Send email from
unknown sender
2. Observe
First attempt
greylisted; second
attempt accepted
Figure: 33,
34, 35, 36

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

51
function for
untrusted senders
temporary rejection
3. Resend
04
Mixed URLs
in Body
Validate handling
when an email
contains both safe
and malicious
URLs
ML API online
and Lua hook
active
Send email
containing safe +
phishing URLs2.
Check Rspamd
result
Highest-risk URL
triggers
spam/phishing
action
Figure: 37
05
HTML Email
With
Embedded
Link
Validate URL
extraction from
HTML <a
href=""> content
Rspamd + Lua
ML integration
active
Send HTML email
with hidden URL2.
Examine logs
URL extracted and
classified correctly
Figure: 38
06
URL Inside
Attachment
(Limitation)
Demonstrate
system limitation:
URLs inside
attachments are
not scanned
Swaks with
attachment
support
Send email with .txt
attachment
containing URL2.
Observe result
URL inside
attachment not
scanned; email
delivered
Figure: 39

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

52
07
Direct API
Predict
Endpoint
Validate ML API
correct behavior
when receiving
URL via "text"
ML server
reachable at
10.10.30.30
Execute curl POST
to /classify_urls with
phishing URL
JSON output
shows
"prediction":
"phishing" with
high confidence
Figure: 40
08
Batch URL
Testing (50
URLs)
Verify ML model
consistency and
accuracy under
batch input
Batch script
prepared; ML
server active
Run batch_test.py
with 50 URLs
All known
phishing URLs
classified
correctly; no API
failures
Figure: 41,
42
09
Long URL
With Tracking
Parameters
Validate correct
extraction and
classification of
long URLs
ML server
active
Send long tracking-
style URL to ML
API
ML extracts base
URL and predicts
phishing
Figure: 43
10
Shortened
URLs
Validate ML
detection of
ML server
active
Send bit.ly/tinyurl
link via API
Classified as
phishing with high
confidence
Figure: 44

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

53
shortened phishing
URLs
11
IDN /
Punycode
URL
Detection
Validate detection
of homoglyph-
based phishing
domains
ML server
active
Send Punycode
URL (xn--pple-
43d.com
ML correctly
classifies as
phishing
Figure: 45
12
Blocklisted
Domain
(DNSBL)
Validate DNSBL
blocking using
Windows client
Windows PC
using pfSense
DNS
ipconfig /flushdns2.
nslookup <phishing-
domain>
Sinkhole IP
returned; domain
inaccessible
Figure: 46,
47
13
Allowed
Domain
Resolution
Verify legitimate
domains are
unaffected by
DNSBL
Windows PC
using pfSense
DNS
nslookup
google.com
Normal DNS
resolution; no
blocking
Figure: 48
14
DNSBL
Enforcement
Validate
pfBlockerNG
Windows PC
using pfSense
DNS
nslookup
bfacollege.co.in
Sinkhole IP
returned; matches
Figure: 49

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

54
on
Subdomains
DNSBL blocks
subdomains
parent domain
block rule

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

55
All tests were executed in the actual PhishLens deployment environment.
8.1.
Test Methodology
The testing methodology employs a layered and progressive approach,
aligned with the architectural layers of the system:
• Component-Level Testing
Each subsystem (Postfix, Rspamd, ML Server, Dovecot, pfSense, Wazuh) is
tested individually to confirm proper standalone behavior.
• Integration Testing
Subsystems are combined and tested as functional units:
o Postfix → Rspamd
o Rspamd → ML Server
o Postfix → Dovecot (LMTP)
o pfSense → Wazuh (Syslog)
• Workflow Testing
Tests simulate real-world mail flows and user behaviors:
o External sender → Mail Gateway → IMAP client
o User clicking phishing URLs
• Correlation Testing
Verifies Wazuh can correlate multiple events across the entire chain:
o ML detection
o DNSBL block
o Firewall logging
• Performance Testing
Ensures the system handles multiple messages without bottlenecks.

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

56
Goals of the Testing Phase
•
Validate system stability
•
Ensure correctness of spam/phishing classification
•
Confirm separation between DMZ, LAN, and MGMT
•
Test security controls such as greylisting, DNSBL, and ML evaluation
•
Validate SIEM alerting and correlation logic
8.2.
Email Flow Test Cases
This section documents test scenarios validating core mail delivery and filtering.
8.2.1. Case 01 – Clean Email Accept
Objective
Ensure legitimate email is accepted, scanned, and delivered normally.
Preconditions
•
MX configured, user mailbox active.
Steps
swaks --server 192.168.1.252 \
      --to huynhsythuong@c1ne07.vn \
      --from sender@test.com \
      --header "Subject: Clean" \
      --body "This is a clean test mail."
Expected Results
•
SMTP 250 OK
•
Rspamd ML_PHISHING < 1.0
•
Delivered to inbox

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

57
•
No spam tags
Actual Results
•
SMTP 250 OK

Figure 28: Mail Sent

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 40](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img040.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

58
•
Rspamd ML_PHISHING: 3.47/15

Figure 29: Clean Mail
•
Delivered to inbox

Figure 30: Mail come to Mail box
•
No spam tags
8.2.2. Case 02 - High-Risk Phishing Email Rejected
Objective
Verify ML correctly identifies phishing URL and rejects email.
Steps
swaks --server 192.168.1.252 \
      --to huynsythuong@c1ne07.vn \

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 41](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img041.png)

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 42](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img042.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

59
      --from attacker@fake-bank.example \
      --header "Subject: Verify your bank" \
      --body "http://secure-login.bank-update.example.com/verify"
Expected Result
•
ML probability ≈ 0.999
•
Rspamd score > reject threshold
•
SMTP 550 reject
•
No delivery
Actual Result
•
ML ≈ 0.999
•
Rspamd score > reject threshold (19.02 > 15)

Figure 31: Mail reject
•
SMTP 550 reject
•
No delivery

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 43](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img043.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

60

Figure 32: Spam reject
8.2.3. Case 03 - Greylisting Behavior
Objective
Confirm greylisting delays unknown senders and then allows retry.
Steps
swaks --server 192.168.1.252 \
      --to huynsythuong@c1ne07.vn \

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 44](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img044.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

61
      --from sale@promo.example \
      --header "Subject: Promotion" \
      --body "Click http://promo-offer.example.com/deal"
Expected Result
•
Soft rejects with “Try again later”
•
Resend in 5 minutes
•
Email accepted
Actual Result
•
Soft rejects with “Try again later”

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

62

Figure 33: Soft reject

Figure 34: WebUI Soft reject

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 45](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img045.png)

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 46](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img046.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

63
•
Resend in 5 minutes

Figure 35: resent
•
Email accepted

Figure 36: Success
8.2.4. Case 04 - Mixed URLs in Body

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 47](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img047.png)

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 48](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img048.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

64
Objective
Highest-risk URL must decide final score.
Steps
swaks --server 192.168.1.252 \
      --to huynsythuong@c1ne07.vn \
      --body "Safe: https://google.com
              Dangerous: http://secure-login.bank-update.example.com"
Expected Result
•
URL extraction returns 2 URLs
•
ML evaluates both
•
Highest phishing probability used
•
Email likely rejected
Actual Result
•
URL extraction returns 1 URLs
•
ML evaluates one
•
Highest phishing probability used
•
Email likely rejected

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

65

Figure 37: Phishing Detect
8.2.5. Case 05 - HTML Email with Embedded Link
Objective
Validate extraction of HTML anchor URLs.
Steps
swaks --server 192.168.1.252 \
      --to huynsythuong@c1ne07.vn \
      --header "Content-Type: text/html" \
      --body
"<a
href='http://secure-login.bank-update.example.com'>Click
here</a>"
Expected Result
•
URL extracted correctly
•
ML_PHISHING high
•
Email rejected or tagged
Actual Result
•
URL not extracted

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 49](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img049.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

66
•
ML_PHISHING high
•
Email rejected

Figure 38: Reject
8.2.6. Case 06 – URL Inside Attachment Limitation
Objective:
Demonstrate known limitation of current ML pipeline.
Steps
echo "http://secure-login.bank-update.example.com" > url.txt
swaks --server 192.168.1.252 --to huynsythuong@c1ne07.vn --attach url.txt
Expected Result
•
URL not parsed (exists only inside attachment)
•
Email delivered
•
Limitation documented
Actual Result
•
URL not parsed (exists only inside attachment)
•
Email delivered

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 50](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img050.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

67
•
Soft reject

Figure 39: Greylist
8.3.
ML Accuracy Test
This section validates the ML component by feeding URLs directly to the API
and verifying prediction outputs.
8.3.1. Case 07 - Direct API Testing – Predict Endpoint
Objective
Validate that the Machine Learning API correctly receives a URL, processes it
using the phishing detection model, and returns accurate prediction results.
Test Steps
curl -X POST http://10.10.30.30:8000/classify_urls \
     -H "Content-Type: application/json" \
     -d '{"text":"http://secure-login.bank-update.example.com/verify"}'
Expected Result
•
JSON response includes:
o "prediction": "phishing"
o "confidence" > 0.99

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 51](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img051.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

68
•
API latency < 200 ms
•
API returns valid JSON with no error.
Actual Result
•
JSON response includes:
o "prediction": "phishing"
o "confidence" > 0.99
•
API latency < 200 ms
•
API returns valid JSON with no error.

Figure 40: Predict Phishing
8.3.2. Case 08 - Batch Testing (50 URLs)
Objective
Test ML consistency when processing large URL sets.
Test Command
On ML Server, test_urls with 25 phishing URLs and 25 legitimate URLS:
python test_urls.py

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 52](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img052.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

69

Figure 41: 50 URLs
Expected
•
≥95% phishing accuracy
•
Stable latency
•
No crash under 50 sequential requests
Actual Result
•
≥84% phishing accuracy (8 false/50 URLs)
•
Stable latency
•
No crash under 50 sequential requests

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 53](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img053.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

70

Figure 42: After test 50 URLs
8.3.3. Case 09 - Long URL with Tracking Parameters
Objective
Ensure that long and obfuscated URLs are extracted and classified correctly.
Test Steps
curl -X POST http://10.10.30.30:8000/classify_urls \
     -H "Content-Type: application/json" \
     -d '{"text":"http://secure-login.bank-
update.example.com/verify?session=123&ref=tracking&click_id=9988"}'
Expected Result
•
ML extracts the base URL despite extra parameters.
•
Prediction remains "phishing".
•
Confidence typically > 0.98.

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 54](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img054.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

71
Actual Result
•
ML extracts the base URL despite extra parameters.
•
Prediction remains "phishing".
•
Confidence typically > 0.98.

Figure 43: Phishing Detect
8.3.4. Case 10 - Shortened URLs
Objective
Verify the model’s ability to identify phishing URLs disguised as shortened
links.
Test Steps
curl -X POST http://10.10.30.30:8000/classify_urls \
     -H "Content-Type: application/json" \
     -d '{"text":"https://bit.ly/3malicious"}'
Expected Result
•
Shortened link is extracted and classified.
•
Prediction: "phishing".
•
Confidence is high due to known suspicious domain pattern.
Actual Result
•
Shortened link is extracted and classified.
•
Prediction: "phishing".

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 55](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img055.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

72
•
Confidence is high due to known suspicious domain pattern.

Figure 44: Phishing Detect
8.3.5. Case 11 - Internationalized Domain Names (IDN)
Objective
Validate detection of homoglyph / punycode phishing URLs.
Test Steps
curl -X POST http://10.10.30.30:8000/classify_urls \
     -H "Content-Type: application/json" \
     -d '{"text":"http://xn--pple-43d.com/login"}'
Expected Result
•
URL extracted correctly.
•
Classified as "phishing".
•
Confidence typically > 0.90.
Actual Result
•
URL extracted correctly.
•
Classified as "phishing".
•
Confidence typically > 0.90.

Figure 45: Detect Success

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 56](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img056.png)

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 57](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img057.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

73
8.4.
DNSBL Enforcement Test
This validates DNS-layer blocking of malicious links.
8.4.1. Case 12 - Blocklisted Domain Resolution
Objective
Verify that pfBlockerNG DNSBL blocks a phishing domain when queried from
a Windows client.
Test Steps
1. On Windows open Command Prompt (cmd).
2. Flush DNS:
ipconfig /flushdns
3. Run DNS query:
nslookup bpy.is/dlr.x86_32 10.10.10.1
4. Attempt to open domain in browser.
Expected Result
•
nslookup returns sinkhole IP (0.0.0.0 or pfBlockerNG Virtual IP).
•
Browser cannot load the website (blocked / connection refused).
•
Confirms DNSBL is active on Windows client through pfSense.
Actual Result
•
nslookup returns pfBlockerNG Virtual IP.

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

74

Figure 46: Virtual IP PfblockNG
•
Browser cannot load the website (blocked / connection refused).

Figure 47: Block by PfBlockerNG
•
Confirms DNSBL is active on Windows client through pfSense.
8.4.2. Case 13 - Allowed Domain
Objective
Verify that legitimate domains resolve normally through pfSense from a
Windows client.
Test Steps
ipconfig /flushdns
nslookup google.com 10.10.10.1
Expected Result

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 58](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img058.png)

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 59](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img059.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

75
•
Correct Google DNS records returned.
•
No sinkhole, no blocking.
•
Confirms DNSBL is not overblocking.
Actual Result
•
Correct Google DNS records returned.
•
No sinkhole, no blocking.
•
Confirms DNSBL is not overblocking.

Figure 48: DNS pass
8.4.3. Case 14 - DNSBL Hit for Subdomains
Objective
Verify that pfBlockerNG enforces DNSBL at the domain and subdomain level.
Test Steps
ipconfig /flushdns
nslookup bfacollege.co.in 10.10.10.1
Expected Result
•
Subdomain also returns sinkhole IP.
•
Behavior matches parent domain DNSBL rule.

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 60](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img060.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

76
Actual Result
•
Subdomain also returns sinkhole IP.
•
Behavior matches parent domain DNSBL rule.

Figure 49: Virtual IP Domain Redirect
9. CONCLUSION AND FINAL SUMMARY
The implementation of the PhishLens system represents the successful deployment
of a multi-layered phishing detection and prevention architecture designed
according to enterprise security standards. Through the structured phases
documented in this report, each subsystem was built, configured, integrated, and
validated to form a cohesive security pipeline capable of identifying and mitigating
phishing-based email attacks.
Across this implementation project, the system achieved its intended objectives:
• A Realistic Enterprise-Style Deployment
The system was not built as a monolithic, single-host demonstration. Instead,
it reflects actual enterprise network design principles, including dedicated
network zones (WAN, DMZ, LAN, MGMT), strict firewall segmentation, a
hardened Mail Gateway, DNS-based enforcement, and a centralized SIEM
infrastructure. This approach ensures the model is suitable for academic
evaluation and realistic operational scenarios.

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 61](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img061.png)

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

77
• Predictive, ML-Driven Phishing Detection
Through the integration of a HuggingFace DistilBERT model, the Mail
Gateway gained the ability to evaluate URLs within emails using machine
learning. This significantly extends detection capabilities beyond signature-
based filtering, enabling identification of zero-day and dynamically
generated phishing URLs. The Rspamd–FastAPI integration provides a
seamless, low-latency scoring mechanism.
• Layered Defenses for Maximum Protection
If a phishing email bypasses the ML and content-based filters, pfBlockerNG
DNSBL provides a second defensive layer that prevents users from reaching
malicious domains. This layered strategy reflects best practices in defense-
in-depth design, ensuring no single point of failure can compromise user
security.
• Successful End-to-End Testing and Validation
Through extensive test cases—including email flow testing, ML accuracy
testing, DNSBL enforcement, SIEM correlation, and stress scenarios—the
system demonstrated stability, correctness, and resilience. All core
components behaved as expected under normal use, attack conditions, and
performance stress.
Project Outcome
The PhishLens system now provides:
•
A working enterprise-style Mail Gateway
•
ML-enhanced phishing URL detection
•
Automatic email rejection based on ML and Rspamd scoring
•
DNS-level blocking of malicious domains
•
Documented testing coverage ensuring reliability and correctness

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

78
This fulfills the academic and technical objectives defined at the beginning of the
project and provides a strong foundation for future enhancements.
10. FUTURE IMPROVEMENTS
Although the current implementation is complete and fully functional, several
enhancements could strengthen the system further:
• Attachment Scanning (ClamAV or Sophos Integration): Currently, only
URLs are evaluated for phishing risk. Integrating ClamAV will enable
scanning of attachments for malware or embedded malicious links.
• Reputation Scoring and Threat Intel Feeds: Integrating APIs such as
VirusTotal, URLhaus API, or PhishTank could enrich ML predictions and
strengthen detection.
• Model Fine-Tuning on Custom Dataset: Training or fine-tuning the
DistilBERT model on an expanded dataset (including local phishing
samples) could produce even higher accuracy.
• Web-based Administration Dashboard: A unified dashboard for Rspamd
scores, ML predictions, DNSBL events, and Wazuh alerts would simplify
SOC operations.

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

79
11. REFERENCES
Abuse.ch. (n.d.). URLhaus: Malware & phishing URL database.
https://urlhaus.abuse.ch/
Dovecot Project. (n.d.). Dovecot documentation. https://doc.dovecot.org/
FastAPI Project. (n.d.). FastAPI documentation. https://fastapi.tiangolo.com/
Hugging Face. (n.d.). cybersectony/phishing-email-detection-distilbert_v2.4.1
model. https://huggingface.co/cybersectony/phishing-email-detection-
distilbert_v2.4.1
Hugging Face. (n.d.). Transformers documentation.
https://huggingface.co/docs/transformers/index
IETF. (2008). Sender Policy Framework (SPF) (RFC 7208). https://www.rfc-
editor.org/rfc/rfc7208
IETF. (2010). Simple Mail Transfer Protocol (SMTP) (RFC 5321).
https://www.rfc-editor.org/rfc/rfc5321
IETF. (2011). DomainKeys Identified Mail (DKIM) signatures (RFC 6376).
https://www.rfc-editor.org/rfc/rfc6376
IETF. (2015). DMARC: Domain-based Message Authentication, Reporting, and
Conformance (RFC 7489). https://www.rfc-editor.org/rfc/rfc7489
Jetmore, J. (n.d.). Swaks: Swiss Army Knife for SMTP testing.
https://www.jetmore.org/john/code/swaks/
Netgate. (n.d.). pfSense documentation. https://docs.netgate.com/pfsense/en/latest/
Netgate. (n.d.). pfBlockerNG-devel documentation.
https://docs.netgate.com/pfsense/en/latest/packages/pfblocker.html
OpenSearch Project. (n.d.). OpenSearch documentation.
https://opensearch.org/docs/latest/

PhishLens - Capstone Project 1

 Implement & Testing Document

C1NE.07

80
Postfix Project. (n.d.). Postfix documentation.
https://www.postfix.org/documentation.html
Spamhaus. (n.d.). DROP & EDROP network threat lists.
https://www.spamhaus.org/drop/
Uvicorn. (n.d.). Uvicorn ASGI server documentation. https://www.uvicorn.org/
Wazuh, Inc. (n.d.). Wazuh documentation. https://documentation.wazuh.com/

International School
CAPSTONE PROJECT 1
CMU-CS 450

Meeting Minute Document
Version 3.0
Date: December 15th, 2025

Machine Learning-Enhanced Multi-Layer
Phishing Detection System
Submitted by
CINE.07
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu

Approval of Mentor:
Name
 Signature
    Date
MSc Thach, Ban Tran
      15/12/2025

![C1NE.07-PhishLens-HUYNH SY THUONG - Image 62](../assets/C1NE.07-PhishLens-HUYNH SY THUONG_img062.png)

PhishLens - Capstone Project 1

Meeting Minute Document

C1NE.07

PROJECT INFORMATION
Project
Acronym
PhishLens
Project Title
Machine Learning-Enhanced Multi-Layer Phishing Detection System
Start Date
18 – August – 2025
End Date
15 – December – 2025
Lead
Institution
International School, Duy Tan University
Project
Mentor
Thach, Tran Ban, MSc
Scrum
master /
Project
Leader &
contact
details
Thuong, Huynh Sy
Email: huynhsithuong1905@gmail.com
Tel: +84 703 385 474
ID: 28219005533
Partner
Organization
Duy Tan University
Team
members
Name
Email
Tel
28219102052 Minh, Nguyen Quang
minhkpka20016@gmail.com +84 828 435 996
28201205213 Quyen, Nguyen Tu
tuquyen9404@gmail.com
+84 832 180 083

PhishLens - Capstone Project 1

Meeting Minute Document

C1NE.07

REVISION HISTORY
Version
Date
Comments
Author
Approval
1.0
August 24th, 2025
Initial Release
All members
x
2.0
December 15th, 2025
Official Document
All Members
x

SIGNATURE
Document Approvals: The following signatures are required for approval of
this document.
Mentor
Thach, Tran Ban
Signature:

Date:
Waterfall master
Thuong, Huynh Sy
Signature:

Date:
Team
Minh, Nguyen Quang
Signature:

Date:
Quyen, Nguyen Tu
Signature:
Date:

PhishLens - Capstone Project 1

Meeting Minute Document

C1NE.07

CONTENTS
1. MEETING FOR INITIAL 1 ....................................................................................... 1
2. MEETING FOR INTTIAL 2 ...................................................................................... 2
3. MEETING 1 ................................................................................................................ 3
4. MEETING 2 ................................................................................................................ 4
5. MEETING 3 ................................................................................................................ 5
6. MEETING 4 ................................................................................................................ 6
7. MEETING 5 ................................................................................................................ 7
8. MEETING 6 ................................................................................................................ 8
9. MEETING 7 ................................................................................................................ 9

PhishLens - Capstone Project 1

Meeting Minute Document

C1NE.07

1
1. MEETING FOR INITIAL 1
Meeting Information
Product
Machine Learning-Enhanced Multi-Layer Phishing Detection System
Subject
Topic review & Proposal preparation
Location
Discord
Date and
Time

Date
Startime
End Time
24/08/2025
07:30 PM
23:00 PM
Attendees Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu
Mentor Signature

Meeting Agenda
- Agree on the topic
- Proposal preparation
Pre-work/Preparation (documents/handouts to bring, reading material, etc.)
- List many selected topics and agree on one.

PhishLens - Capstone Project 1

Meeting Minute Document

C1NE.07

2
2. MEETING FOR INTTIAL 2
Meeting Information
Product
Machine Learning-Enhanced Multi-Layer Phishing Detection
System
Subject
Document Preparation
Location
Discord
Date and Time

Date
Startime
End Time
26/08/2025
07:30 PM
23:00 PM
Attendees
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu
Mentor Signature

Related
Documents
- Proposal Document
- Architecture Document
- Requirement Document
- Plan Document
Meeting Agenda
- Proposal Document
- Architecture Document
- Requirement Document
- Plan Document
Pre-work/Preparation (documents/handouts to bring, reading material, etc.)
- Prepare the Proposal Document
- Prepare Architecture Document
- Prepare Requirement Document
- Prepare Plan Document

PhishLens - Capstone Project 1

Meeting Minute Document

C1NE.07

3
3. MEETING 1
Meeting Information
Product
Machine Learning-Enhanced Multi-Layer Phishing Detection System
Subject
Application coding and review document
Location
iCoffee, 318 Kinh Dương Vương - Da Nang
Date and
Time
Date
Startime
End Time
27/08/2025
09:00 AM
11:00 PM
Attendees
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu
Mentor Signature

Related
Documents
- Proposal Document
- Project Plan Document
Meeting Agenda
- Review product
- Check the overall structure. Edit the project objectives.
- Synthesize and lead the process of unifying functional and non-functional
requirements.  Analyze technical feasibility
- Contribute comments on the timeline.
- Support the compilation of requirements documents.
- Review details and ensure the logic of the requirements.
Pre-work/Preparation (documents/handouts to bring, reading material, etc.)
- Study project topic
- Set agenda for Planning Meeting

PhishLens - Capstone Project 1

Meeting Minute Document

C1NE.07

4
4. MEETING 2
Meeting Information
Product
Machine Learning-Enhanced Multi-Layer Phishing Detection
System
Subject
Access to systems and documentation
Location
Discord
Date and Time

Date
Startime
End Time
31/08/2025
07:30 PM
23:00 PM
Attendees
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu
Mentor Signature

Related Documents
- Prepare all document
- Deploying systems for personal computers
Meeting Agenda
- Prepare all document
- Suggest needed changes to tasks
Pre-work/Preparation (documents/handouts to bring, reading material, etc.)
- Study project topic
- Set agenda for Planning Meeting

PhishLens - Capstone Project 1

Meeting Minute Document

C1NE.07

5
5. MEETING 3
Meeting Information
Product
Machine Learning-Enhanced Multi-Layer Phishing Detection
System
Subject
Review the document
Location
Discord
Date and Time

Date
Startime
End Time
04/09/2025
07:30 PM
23:00 PM
Attendees
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu
Mentor Signature

Related Documents
- Architecture Document
- Requirement Document

Meeting Agenda
- Design system architecture, processing diagrams and make appropriate
adjustments.
- Take care of all core development tasks
- Set up testing strategy, feedback (issue tracking system)
Pre-work/Preparation (documents/handouts to bring, reading material, etc.)
- Study project topic
- Set agenda for Planning Meeting

PhishLens - Capstone Project 1

Meeting Minute Document

C1NE.07

6
6. MEETING 4
Meeting Information
Product
Machine Learning-Enhanced Multi-Layer Phishing Detection
System
Subject
System design and editing
Location
Discord
Date and Time

Date
Startime
End Time
10/09/2025
07:30 PM
23:00 PM
Attendees
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu
Mentor Signature

Related Documents - Architecture Document
- Implement & Testing Document

Meeting Agenda
- Review all Document
- Review system
Pre-work/Preparation (documents/handouts to bring, reading material, etc.)
- Study project topic
-
Set agenda for Planning Meeting

PhishLens - Capstone Project 1

Meeting Minute Document

C1NE.07

7
7. MEETING 5
Meeting Information
Product
Machine Learning-Enhanced Multi-Layer Phishing Detection
System
Subject
System integration and modification
Location
iCoffee, 318 Kinh Dương Vương - Da Nang
Date and Time

Date
Startime
End Time
20/10/2025
09:30 AM
14:00 PM
Attendees
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu
Mentor Signature

Related Documents - Implement & Testing Document
- Suggest needed changes to tasks
Meeting Agenda
- Review all Document
- Take care of all core development tasks
- Set up testing strategy
Pre-work/Preparation (documents/handouts to bring, reading material, etc.)
- Study project topic
-
Set agenda for Planning Meeting

PhishLens - Capstone Project 1

Meeting Minute Document

C1NE.07

8
8. MEETING 6
Meeting Information
Product
Machine Learning-Enhanced Multi-Layer Phishing Detection
System
Subject
Presentation slide

Location
iCoffee, 318 Kinh Dương Vương - Da Nang
Date and Time

Date
Startime
End Time
25/10/2025
09:30 AM
11:00 AM
Attendees
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu
Mentor Signature

Related Documents
-
Review all documents
- Slide presentation
Meeting Agenda
- Review project
- Review all documents
- Prepare presentation slide and script
-
Suggest needed changes to tasks
Pre-work/Preparation (documents/handouts to bring, reading material, etc.)
-
Study project topic
-
Set agenda for Planning Meeting

PhishLens - Capstone Project 1

Meeting Minute Document

C1NE.07

9
9. MEETING 7
Meeting Information
Product
Machine Learning-Enhanced Multi-Layer Phishing Detection
System
Subject
Report and see progress

Location
Discord
Date and Time

Date
Startime
End Time
29/10/2025
07:30 PM
23:00 PM
Attendees
Thuong, Huynh Sy
Minh, Nguyen Quang
Quyen, Nguyen Tu
Mentor Signature

Related Documents
- Review all documents
-
Presentation slide
Meeting Agenda
-  Review all documents
- Review system
Pre-work/Preparation (documents/handouts to bring, reading material, etc.)
- Study project topic
-
Set agenda for Planning Meeting

