# YCompany — eClaims Platform
# Project Overview and Strategy Document

**Nagarro Software Pvt. Ltd.**

**Microsoft Architecture Group**

**Author:** Abhishek Singh
**Version:** 1.0
**Date:** July 2026

---

## Revision History

| Version | Date | Author/Contributor | Comments |
|---------|------|--------------------|----------|
| 1.00 | July 2026 | Abhishek Singh | Initial draft — promotion assignment submission |

---

## Table of Contents

1. Introduction
2. Strategy Overview
3. Glossary
   - 3.1 Terms

---

## 1. Introduction

YCompany is a prominent insurance provider in the United States, offering auto, term, and life insurance products to more than 200 million customers across multiple geographies. While the company’s policy sales and management processes are well-established and largely digital, the claims processing function has remained manual and paper-heavy, resulting in slow settlement cycles, high operational costs, and declining customer satisfaction.

This document provides a concise introduction to the **eClaims — Electronic Claims Processing** initiative, which aims to fully digitize and automate YCompany’s end-to-end auto insurance claims process. The initiative is being approached as a **cloud-native, microservices-based modernization** of the existing manual workflow, built on Microsoft Azure and the .NET 8 ecosystem.

### Scope of the Initiative

The eClaims initiative covers the following:

- **Customer Portal:** A web-based portal allowing customers to file claims (FNOL), upload supporting documents, track claim status in real time, select repair workshops, book rental vehicles, and make electronic payments.
- **Internal Portal:** Role-based access for Surveyors, Adjusters, Case Managers, Auditors, Regional Managers, and Top Management — each with tailored dashboards and actions.
- **Partner Workshop Portal:** A dedicated portal for in-network vehicle repair workshops to manage work orders, update repair progress, and track incoming electronic payments.
- **Notification and Alert System:** Real-time email and SMS notifications sent to all relevant parties at every claim lifecycle event.
- **Document Management:** Secure storage, archival, and retrieval of all claim documents with 7-year retention for regulatory compliance.
- **Analytics and Reporting:** Predefined management reports covering claims processing time, regional claim volumes, fraud rates, and outstanding claims ageing.

### Problem Summary

The current state at YCompany is characterized by:

1. No digital interface for customers to submit or track claims
2. Manual field assessments by surveyors with no real-time data capture
3. Claim settlement paid by physical cheque — slow and error-prone
4. Partner workshops unable to receive electronic work assignments or payments
5. No management visibility into claims analytics or processing bottlenecks
6. No fraud detection capability

The eClaims platform resolves each of these through a fully integrated, event-driven digital system.

---

## 2. Strategy Overview

### 2.1 Modernization Approach

The eClaims initiative follows a **greenfield cloud-native build** strategy rather than a lift-and-shift of the existing manual process. This approach is justified because:

- The existing process is entirely manual; there is no legacy application to migrate — only process documentation
- A greenfield build allows the architecture to be designed correctly from the start, without technical debt from a legacy codebase
- The chosen technology stack (.NET 8 + Azure + React) provides a modern, scalable foundation for future enhancements (ML-based fraud detection, mobile app, multi-line insurance expansion)

### 2.2 Architecture Strategy

The system follows a **microservices architecture** with the following characteristics:

| Characteristic | Implementation |
|---|---|
| Independent deployability | Each bounded context (Claims, Adjudication, Payment, Documents) is a separate ASP.NET Core service with its own database |
| Event-driven communication | Azure Service Bus Topics carry domain events between services asynchronously |
| API-first design | All services expose versioned REST APIs; documented via OpenAPI (Swagger) |
| Security by design | JWT Bearer tokens at every API boundary; RBAC enforced at service level; WAF at edge |
| Observability built-in | Every service emits structured logs to Azure Log Analytics and distributed traces via OpenTelemetry |
| Infrastructure as code | All Azure infrastructure defined in Terraform; repeatable across environments |

### 2.3 Delivery Strategy

The project will be delivered in **phases** to manage risk and deliver value incrementally:

| Phase | Duration | Deliverable |
|---|---|---|
| Phase 1: Requirements and Design | 2 months | Finalized HLD, LLD, API contracts, DB schema, environment setup |
| Phase 2: Implementation | 7 months | All microservices, 3 web portals, CI/CD pipeline, infrastructure |
| Phase 3: Testing | 4 months (overlaps Phase 2 tail) | Unit, integration, system, performance, security testing |
| Phase 4: UAT | 2 months | Business UAT with YCompany; 2 UAT cycles; bug fixes and sign-off |
| Phase 5: Go-Live and Transition | 2 months | Production deployment; hypercare; documentation handover |

**Total indicative duration: 14 months**

**Team composition (indicative):** 1 Solution Architect, 4 .NET Backend Developers, 2 Frontend Developers, 2 QA Engineers, 1 DevOps Engineer, 1 Business Analyst, 1 Project Manager

### 2.4 Risk Management Summary

| Risk | Mitigation |
|---|---|
| Scope creep (insurance domain complexity) | Firm In-Scope / Out-of-Scope list agreed at project start; change control process |
| Integration delay with Policy Management System | Early API contract agreement; mock stubs used during development |
| Partner workshop onboarding delays | Parallel onboarding stream; simplified portal design with training material |
| Regulatory compliance gaps | Legal review of data retention and audit requirements before design is finalized |
| Performance at 200M customer scale | Load testing with realistic data volumes in Staging before go-live |

---

## 3. Glossary

### 3.1 Terms

| Term | Definition |
|---|---|
| eClaims | The Electronic Claims Processing platform that is the subject of this initiative |
| FNOL | First Notice of Loss — the initial report filed by a customer when an incident occurs |
| YCompany | The fictional US-based insurance provider used as the case study client |
| Adjuster | Insurance professional who investigates and determines the value of a claim |
| Surveyor | Field agent who inspects vehicle damage and submits a damage assessment report |
| Case Manager | Senior insurance staff responsible for overseeing claim end-to-end; can delegate or override |
| Auditor | Compliance role with read-only access to all claim data and documentation |
| Work Order | Document submitted by a partner workshop detailing repair scope and cost estimate |
| Partner Workshop | In-network vehicle repair facility integrated with the eClaims portal |
| Microservices | Architectural pattern where the system is composed of small, independently deployable services |
| Azure Service Bus | Microsoft Azure managed messaging service used for asynchronous event-driven communication |
| AKS | Azure Kubernetes Service — managed Kubernetes container orchestration platform |
| CI/CD | Continuous Integration / Continuous Deployment — automated build, test, and deployment pipeline |
| IaC | Infrastructure as Code — defining cloud infrastructure in code (Terraform) rather than manually |
| NFR | Non-Functional Requirement — system qualities such as availability, performance, and security |
| RBAC | Role-Based Access Control — permissions defined by user role, not by individual identity |
| OWASP | Open Web Application Security Project — standard for web application security best practices |
| SLA | Service Level Agreement — contractual uptime and performance commitment |
| UAT | User Acceptance Testing — business validation of the system before go-live |
