![](../assets/Project Plan Document_img001.png)

---

International School

CAPSTONE PROJECT 1

CMU-CS 450

Project Plan Document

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
| 1.0 | September 29th, 2025 | Initial Release | All members | x |
| 2.0 | December 15th, 2025 | Official Document | All Members | x |
## TABLE OF CONTENTS

[1. INTRODUCTION](#introduction)  
[2. PROJECT SUMMARY](#project-summary)  
[2.1. Purpose](#purpose)  
[2.2. Project Goals and Objectives](#project-goals-and-objectives)  
[2.3. Scope Definition](#_Toc214054932)  
[3. ROLES AND RESPONSIBILITIES](#roles-and-responsibilities)  
[4. COMMUNICATION, TRACKING AND REPORTING PLAN](#communication-tracking-and-reporting-plan)  
[5. PROJECT TEAM INFORMATION](#project-team-information)  
[6. CONFIGURATION MANAGEMENT](#configuration-management)  
[7. MILESTONE LIST](#milestone-list)  
####### LIST OF TABLES
[Table 1: Assignment of roles and responsibilities ](#_Toc215851788)  
[Table 2: Communication and reporting tracking plan ](#_Toc215851789)  
[Table 3: Contact infomation ](#_Toc215851790)  
[Table 4: Phishlens project milestone plan ](#_Toc215851791)  
# INTRODUCTION
This Project Plan defines the strategy, structure, and management processes for the PhishLens project. It outlines the project goals, scope, roles, communication strategy, configuration management, and the detailed milestone schedule.\
This plan ensures all team members and stakeholders stay aligned on expectations, deliverables, and progress throughout the project lifecycle. It also serves as a reference point for tracking updates, identifying risks, and maintaining consistency during implementation.
# PROJECT SUMMARY
## Purpose
PhishLens aims to develop a practical and enterprise-oriented email phishing detection system, leveraging a multi-layer architecture centered around a Machine Learning--augmented Mail Gateway.\
The updated scope of the project reflects the real implementation:
- Email phishing detection is the primary focus.
- DNS-based protection is implemented using pfBlockerNG on pfSense.
- Wazuh SIEM remains responsible for centralized visibility and alerting.
> The system is designed for organizations that require on-premises security control, strong phishing resistance, and unified monitoring without depending on external cloud vendors.
## Project Goals and Objectives
> The revised project goals reflect the current actual system architecture and priorities:
>
> Primary Objectives
1. Build an ML-Enhanced Email Phishing Detection Gateway\
Implement Postfix + Rspamd integrated with a Machine Learning API to classify phishing emails and detect malicious URLs embedded in messages.
2. Enable On-Premises DNS-Level Blocking via pfBlockerNG\
Prevent users from accessing phishing links by enforcing DNS filtering through pfBlockerNG and curated threat intelligence feeds.
3. Centralize Security Visibility Using Wazuh SIEM\
Aggregate logs from Postfix, Rspamd, pfSense, and pfBlockerNG; correlate events; and deliver automated notifications to administrators (Discord, email).
4. Provide a Realistic Enterprise Simulation Environment\
Use a VMware-based multi-zone architecture (WAN, LAN, DMZ, MGMT) to realistically emulate corporate email flows, threat events, and responses.
5. Deliver a Measurable and Reproducible Evaluation\
Assess detection accuracy, false positive rate, DNS block effectiveness, latency, and overall system reliability.
> Secondary Objectives
- Maintain modularity to allow future extension (e.g., sandboxing, URL rewriting, more advanced ML models).
- Provide administrator-ready documentation, diagrams, testing evidence, and incident simulation scenarios.
1. Scope Definition
The PhishLens project involves designing and deploying a multi-layer phishing detection system using email filtering, DNS RPZ, network IPS, and a centralized SIEM. It integrates a Machine Learning API for detecting phishing emails and URLs. The system is developed and tested in a virtual lab environment simulating real-world attacks. Out of scope are public deployment, DDoS protection, malware sandboxing, and commercial tool integration. The solution assumes a LAN-based setup with all traffic routed through a pfSense firewall.
# ROLES AND RESPONSIBILITIES
Roles | Responsibilities | Participants
| |---|---|---| |  |  |  |
Project Manager | Lead planning, manage schedule, oversee architecture, configure Mail Gateway, pfSense, pfBlockerNG, Wazuh; perform ML integration; coordinate team tasks. | Huynh Sy Thuong
Building the system | Implement ML API, build datasets, run evaluations, test email flows and DNS blocking, validate SIEM correlation. | Huynh Sy Thuong Nguyen Quang Minh
Manage documents | Manage documents, produce reports, create diagrams, prepare final files for supervisor review, assist with testing records. | Huynh Sy Thuong Nguyen Quang Minh Nguyen Tu Quyen
Research & Data Support | Assist dataset collection, labeling, literature review, and hypothesis validation. | Nguyen Tu Quyen
Mentor | Provide guidance, technical recommendations, and oversight | MSc. Tran Ban Thach
: Table 1: Assignment of roles and responsibilities
# COMMUNICATION, TRACKING AND REPORTING PLAN
Regular communication and reporting among team members are essential to ensure the project progresses smoothly and meets quality standards. Tracking key aspects such as time, budget, and risks helps keep the project on course. Regular meetings with the project mentor also contribute to improved outcomes.

  **Type of Communication**                                  **Medium**         **Frequency**         **Owner**           **Audience**
  ---------------------------------------------------- ---------------------- ----------------- --------------------- ---------------------
  **Review the Status of the Project with the Team**      Discord Meeting          Weekly          Project Manager        Project Team

  **Update Plan, Tracking Progress**                    Google Drive Discord       Weekly          Project Manager        Project Team

  **Project Status Report**                               Discord Meeting      Every one weeks     Project Manager     Mentor Project Team

  **Ask, Review Problems**                                      Zalo              As Needed      Project Team Member   Mentor Project Team
: Table 2: Communication and reporting tracking plan
|---|
# PROJECT TEAM INFORMATION

  **Name**               **Role**   **Contact Email Address**     **Tel**
  ---------------------- ---------- ----------------------------- -----------------
  MSc. Thach, Tran Ban   Mentor     tranbanthach@dtu.edu.vn       +84 931 270 979

  Huynh Sy Thuong        Leader     huynhsithuong1905@gmail.com   +84 703 385 474

  Nguyen Quang Minh      Member     minhkpka20016@gmail.com       +84 828 435 996

  Nguyen Tu Quyen        Member     tuquyen9404@gmail.com         +84 832 180 083

  : **Table 3:** Contact infomation

# CONFIGURATION MANAGEMENT

The list of documents related to the configuration management process is as follows:

\- Project Proposal

\- Project Plan

\- Architecture Documentation

\- System Implementation

\- Requirement

\- Reflection

\- Meeting

# MILESTONE LIST

| No. | Task | Task Owner | Duration (Days) | Start | Finish |
|---|---|---|---|---|---|
| 1.0 | Startup & Planning |  |  |  |  |
| 1.1 | Kickoff meeting, role assignment, timeline agreement | Thuong | 3 | 15/08/25 | 17/08/25 |
| 1.2 | Requirement Analysis & Feasibility Study | Team | 5 | 18/08/25 | 22/08/25 |
| 1.3 | Finalize Project Proposal & Timeline | Thuong | 3 | 23/08/25 | 25/08/25 |
| 2.0 | Implementation |  |  |  |  |
| 2.1 | pfSense installation & network segmentation | Team | 5 | 26/08/25 | 30/08/25 |
| 2.2 | NAT rules & routing for Mail Gateway (WAN→DMZ:25) | Thuong, Minh | 2 | 31/08/25 | 01/09/25 |
| 3.0 | Mail Gateway |  |  |  |  |
| 3.1 | Install Postfix, Dovecot, Rspamd | Team | 10 | 01/09/25 | 10/09/25 |
| 3.2 | Configure Mail Authentication for inbound validation. | Thuong, Quyen | 4 | 11/09/25 | 14/09/25 |
| 3.3 | Rspamd tuning & policy adjustments | Thuong, Minh | 4 | 15/09/25 | 18/09/25 |
| 4.0 | ## DNS Blocking |  |  |  |  |
| 4.1 | Deploy pfBlockerNG & import phishing/malware feeds | Thuong, Minh | 4 | 19/09/25 | 22/09/25 |
| 4.2 | Verify DNSBL blocking behavior | Thuong, Quyen | 4 | 23/09/25 | 25/09/25 |
| 5.0 | Machine Learning Layer |  |  |  |  |
| 5.1 | Dataset collection (phishing URL sources) | Team | 5 | 26/09/25 | 30/09/25 |
| 5.2 | Model pulling & evaluation | Thuong, Minh | 8 | 01/10/25 | 08/10/25 |
| 5.3 | ML API development (FastAPI) | Thuong | 6 | 09/10/25 | 14/10/25 |
| 5.4 | Integrate ML with Rspamd Lua module | Thuong | 3 | 15/10/25 | 17/10/25 |
| 6.0 | SIEM & Alerting |  |  |  |  |
| 6.1 | Wazuh server deployment | Team | 6 | 18/10/25 | 23/10/25 |
| 6.2 | Mail Gateway + pfSense + pfBlockerNG log integration | Team | 4 | 24/10/25 | 27/10/25 |
| 6.3 | Discord alerting setup | Team | 3 | 28/10/25 | 30/10/25 |
| 7.0 | System testing |  |  |  |  |
| 7.1 | Internal email flow verification (LMTP → Dovecot) | Thuong, Quyen | 3 | 31/10/25 | 02/11/25 |
| 7.2 | External → Internal SMTP testing | Thuong, Minh | 4 | 03/11/25 | 06/11/25 |
| 7.3 | Phishing email simulations (ML + Rspamd) | Thuong | 4 | 07/11/25 | 10/11/25 |
| 7.4 | DNS block testing (pfBlockerNG) | Quyen | 3 | 11/11/25 | 13/11/25 |
| 7.5 | False-positive tuning & threshold optimization | Team | 3 | 14/11/25 | 16/11/25 |
| 8.0 | Report & Finalization |  |  |  |  |
| 8.1 | Update document | Team | 2 | 17/11/25 | 18/11/25 |
| 8.2 | Requirements & Architecture Documentation | Team | 5 | 19/11/25 | 23/11/25 |
| 8.3 | Implementation & Testing Documentation | Team | 5 | 24/11/25 | 28/11/25 |
| 8.4 | Final slide deck & demo script | Team | 3 | 29/11/25 | 01/12/25 |
| 8.5 | Supervisor review & adjustments | Team | 3 | 02/12/25 | 04/12/25 |
| 8.6 | Final defense presentation | Team | 1 | 20/12/25 | 28/12/25 |
: **Table 4:** Phishlens project milestone plan
