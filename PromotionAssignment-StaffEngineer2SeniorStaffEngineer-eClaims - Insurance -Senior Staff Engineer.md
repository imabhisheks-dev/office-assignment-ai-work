# eClaims — Electronic Claims Processing (V1.0)

> Copyright © 2016 Nagarro Software Pvt. Ltd.
>
> All rights reserved. This document is confidential and proprietary to Nagarro Software Pvt. Ltd. and no part of it should be reproduced, published, transmitted or distributed in any form or by any means — electronic, mechanical, photocopying, recording or otherwise — or stored in any information storage or retrieval system of any nature, nor should it be disclosed to third parties without the prior express written authorization of Nagarro Software Pvt. Ltd.

**Promotion Case Study — Assessment for Senior Staff Engineer**

---

## Table of Contents

1. Introduction
2. Problem Statement
3. Project Requirements
4. eClaims Application
   - 4.1 Web Application
   - 4.2 Alert and Notification System
5. Design Requirements
   - 5.1 Functional Requirements
   - 5.2 Non-Functional Requirements
6. Artifacts
7. Assignment
8. Guidelines

---

## 1 Introduction

"YCompany" is one of the renowned names among insurance providers in the industry, providing auto insurance to customers in the US. The company's product offerings include auto, term and life insurance.

This document describes a problem that "YCompany" is currently facing. The company is planning to modernize the claims processing part of the application.

This case study is technology agnostic. You are expected to go through the problem and, based on your understanding, propose solutions to the various questions at the end of this document.

---

## 2 Problem Statement

"YCompany" serves more than 200 million customers across various geographies. Being a key player in its business area, it has been facing challenges with the manual process currently in place. While the process of selling insurance policies is electronic and well organized, the claim processing part of the business is still manual and heavily driven by manual touch points, which causes a lot of pain for the customer.

Being a manual process, the customer claim settlement time is large and claims are sent out as cheques. This has resulted in customer dissatisfaction and YCompany losing customer confidence.

There is additional overhead with the claims adjuster process being manual. Currently the claims adjuster must submit a manual assessment from the field to the back office, which then validates the assessment against the claims submitted — both cost inefficient and time consuming. As a manual process, the customer has no way of tracking the state of the claim or being well informed on when and how much claim payment they can expect. As the claims data is not collected electronically, YCompany has no way of running analytics on the data.

Creating detailed reports for higher management is not in place, which prevents higher management from making business improvement decisions in a timely fashion.

The manual process also causes challenges for 3rd party providers like service centers and workshops, as they must wait for the claim approval amount before they can start work, and their payment time is affected since payments are not done electronically.

This has resulted in YCompany losing competitive edge in the market, as competitors provide better claim settlement times and constant updates to customers.

---

## 3 Project Requirements

"YCompany" wants to build a customer portal and mobile app to inform of an accident or loss and submit accident details (e.g., photograph of accident, police report). Once the first information is received, a claims ID should be generated corresponding to the policy and incident. Incident manager, adjuster and surveyor should be notified. The customer should be constantly updated with the status of claims processing.

The customer should be provided a list of partner workshops where they can take the vehicle for repairs. The customer can choose a partner or external workshop. For partner workshops, the customer should be able to set up an appointment from the customer site itself, and the partner workshop should be informed of the initial accident details. Once the vehicle is dropped off, based on policy coverage the user should be able to select a rental vehicle from the Car Rental partner from the customer site. Any change in vehicle status should notify the customer.

The surveyor should be able to assess the damage once the vehicle is in the workshop and submit the report to the back office. Once submitted electronically, the adjuster should be able to valuate the claim and approve the amount. Once approved electronically, the customer should be notified of the approved amount, with notification also sent to the workshop. The workshop should keep updating repair status, which is notified to the customer, including any changes in expected delivery date.

On completion of work, the customer should be able to pay the due amount electronically from the website itself.

The partner workshop should be able to log in and upload work orders with respect to car repairs and estimates, and track their payments based on incidents addressed.

The claims department should be able to generate reports on claims processed, processing time, fraudulent claims, and ageing matrix for long-pending claims. Reports should be creatable based on different roles (Adjuster, Surveyor, Case Manager, Workshop). All information interchange should be electronic, completely avoiding paperwork.

Claims received and processed should be stored in a central document management system for auditing and compliance.

### Customer Portal and App
- Customer can create a login using their policy details
- Customer can change the correspondence address
- Customer can change the billing cycle
- Customer can make electronic payment
- Customer can submit claims
- Customer can submit any supporting document
- Customer is notified/alerted if any status change happens on claims
- Customer can check Partner Service providers (Repair workshop, authorized service station, Car Rental) based on location or zip
- Customer can track repair based on work order and progress report submitted by the Repair agency

### Incident Management
- Case Management team is automatically assigned based on availability of Surveyor, Adjuster and Case Manager, keeping in mind the Surveyor field office covers the repair area
- Surveyor can submit assessment online via website or app; on submission the adjuster is notified
- Adjuster can view the claim, supporting documents and assessment report online and adjudicate based on policy coverage
- If Surveyor or Adjuster is unavailable, the Case Manager can delegate processing to another Surveyor or Adjuster
- Case Manager can view complete case details and make adjustments overriding the Adjuster and Surveyor
- Auditor can view all details pertaining to claims and any processing

### 3rd Party Integrations
- In-network Vehicle Repair Workshops can provide detailed work orders and estimates for the claim
- They can provide constant updates on work being done/completed
- Their updates are notified to the customer (email/SMS) along with delivery date
- They can provide final bill amount; the customer is notified prior and can pay from the site
- 3rd Party providers can track claims payment status

### Internal Users Reporting
- Internal users can log in to the portal
- Only authorized Case Managers can generate reports for the claims they have received
- Regional Managers can see details for claims in their region, including:
  - Claims Processing Time
  - Claims amount paid out
  - Number of claims by geography
- Top management can generate reports on how each region is processing claims — which region receives more claims, which has higher claim amounts paid out

### Document Management
- Every claims document should be saved and archived for further auditing and processing

### Alerts and Notification
- Alerts/notifications should be sent constantly to all relevant parties notifying them of any progress or status change of claims
- All customer communication should be archived for future reference, auditing and compliance

---

## 4 eClaims Application

The proposed eClaims System will essentially provide the following:

- **Web application or Mobile App** — available to authorized users such as customers, case managers, auditors, reporting, etc.
  - Customer Portal
  - 3rd Party Provider Portal
  - Internal Portal
- **Alert and notification system** — analyzes the time to resolve for any incident
- **Reporting**
- **Document Management**

### 4.1 Web Application

The web application will allow legitimate users to access the application and perform their desired tasks. Some desired features/functionalities are mentioned above.

### 4.2 Alert and Notification System

Customers and concerned parties should be notified (via SMS/Email) as soon as claims status changes.

---

## 5 Design Requirements

- Design for evolution, flexibility and reuse
- Componentize functionality as services
- eClaims environment should be up and running 24 × 7. In case of any crashes, the system should restart on its own
- System should be reliable
- System should have enough logging to help debug any error condition

### 5.1 Functional Requirements

1. The proposed system shall be based on well-defined data and interface standards.
2. The system should utilize an identity management system with role-based user authentication and authorization.
3. Actions the different roles can perform within the system must be configurable without code changes.
4. The system should be able to store, backup, and recover system data in a distributed environment.
5. The system should enforce encryption strategies for sensitive data at rest. Security of confidential business data should comply with industry standards.
6. The system should handle non-repudiation and consider fraudulent claims.

### 5.2 Non-Functional Requirements

1. System should have a flexible design and handle increased load in the future.
2. It should support both on-premise and cloud-based deployment with auto-scaling to match demand.
3. The solution must complete 99% of provided services in less than 5000 milliseconds, over both peak and non-peak hours.
4. The solution must provide the ability to monitor and maintain the system, and include testability, configurability and upgradeability.
5. The solution must guard against various security threats (OWASP Top 10 etc.). System components should utilize industry-proven security standards and protocols.
6. System is only in English with no multi-lingual requirements.

---

## 6 Artifacts

The following artifacts should be used to complete the assignment:

1. **Estimation** — https://nagarro.sharepoint.com/sites/ascoe/pages/detail.aspx?id=1&type=Templates
2. **Solution Approach Design Document** — https://nagarro.sharepoint.com/sites/ascoe/pages/detail.aspx?id=9&type=Templates
3. **DAR Template** — DAR Template.docx

---

## 7 Assignment

The following are the overall tasks for the assignment.

### Q1. Create a Solution Approach Document containing high-level solution design.

*Note: Use the Solution Approach template. Pull out NFR into a single page as appropriate. Also provide the source files (Visio) of the diagrams you create.*

Your solution approach must have the following concepts:
1. Detailed solution architecture covering multi-layer design and approach
2. Non-Functional Requirements coverage
3. Technology Stack
4. Performance and Scalability
5. Assumptions & Scope (In Scope / Out of Scope)
6. References / Appendix (if any)

### Q2. Create an estimation for the selected technology.

*Note: Use the Estimation Sheet Template. Also provide the tentative schedule & resource plan for the project implementation.*

Cover all stages of the below phases in Excel and give final numbers:
1. Requirement Specifications and System Design
2. Implementation
3. Testing
4. UAT
5. Documentation, Go-Live, and Transition to operations
6. Project Management and Coordination

### Q3. Create a DAR to define technology adoption for workflow / document management system and NFR.

*Note: Your document should have a detailed comparison of tools / technologies and your recommendation.*

DAR Document containing:
1. Identification and explanation of tools for comparison
2. Explanation of each attribute of comparison in detail
3. Comparison Matrix
4. Recommended Tool
5. Risks
6. Assumptions
7. Pricing
8. References

### Q4. A minimal working POC showcasing the key features of the proposed solution.

**Technology:** MEAN / PHP / .Net / J2EE (or any language of your choice)

The evaluation criteria will focus on the below key concepts rather than solely on coding and full-fledged implementation:
- Design considerations of the application
- Layers, tiers and modules of the application
- Appropriate project folder structures for various layers like presentation, business, data access, etc.

---

## 8 Guidelines

- Take relevant assumptions during application architecting/designing wherever requirements are unclear or information is not provided in this case study.

The following guidelines must be adhered to when you create your deliverables:

1. Your deliverables (documentation, etc.) must be in a client-ready presentable format — no grammatical mistakes, formatting issues, etc.
2. Please stick to the format of the templates provided in the Artifacts section.
3. For diagrams, you can use or take hints from AG — Architecture Design Guidelines: http://coe/portfolio/diagram-preparation-guidelines-best-practices
4. Your POC solution must be zipped after cleanup of all referenced assemblies (if any). Your solution should build/compile and run after unzipping.