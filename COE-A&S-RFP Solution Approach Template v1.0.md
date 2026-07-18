# YCompany — eClaims Platform
# Solution Approach Document

**Nagarro Software Pvt. Ltd.**
**Microsoft Architecture Group (MSAG)**

**Author:** Abhishek Singh
**Version:** 1.0
**Date:** July 2026
**Status:** Draft for Panel Review

---

## Revision History

| Version | Date | Author | Comments |
|---------|------|--------|----------|
| 1.0 | July 2026 | Abhishek Singh | Initial draft — promotion assignment submission |

---

## Table of Contents

1. Preface
2. Introduction
   - 2.1 Business Context
   - 2.2 Problem Statement
   - 2.3 Stakeholders
3. Solution Strategy Overview
   - 3.1 Approach and Guiding Principles
   - 3.2 As-Is vs To-Be
4. Solution Architecture
   - 4.1 Layered Architecture
   - 4.2 Bounded Contexts and Services
   - 4.3 Communication Patterns
   - 4.4 Deployment Architecture
5. Technology Stack
6. Non-Functional Requirements Coverage
7. Performance and Scalability
8. Assumptions and Scope
   - 8.1 In Scope
   - 8.2 Out of Scope
   - 8.3 Assumptions
9. Glossary
- Appendix A: References

---

## 1 Preface

This document presents the Solution Approach for the eClaims — Electronic Claims Processing platform proposed for YCompany, a prominent US-based auto insurance provider. The document is authored as part of the Senior Staff Engineer promotion assignment under Nagarro's Architecture and Solutioning (A&S) Center of Excellence.

The purpose of this document is to articulate a technology-agnostic, yet architecturally grounded, approach to modernizing YCompany's manual insurance claims process. It covers the high-level solution architecture, technology stack selection, non-functional requirements strategy, performance and scalability approach, and the scope boundaries of the proposed solution.

This document is intended for a technical audience including solution architects, senior engineers, and client stakeholders involved in evaluating the proposed solution.

---

## 2 Introduction

### 2.1 Business Context

YCompany is one of the prominent names among insurance providers in the US, offering auto, term, and life insurance to more than 200 million customers across various geographies. While the company's policy sales and management process is well-established and electronic, the claims processing part of the business has remained manual, paper-heavy, and operationally inefficient.

The competitive insurance market now demands real-time claim tracking, fast settlement cycles, and frictionless digital experiences for customers. Competitors have already moved to electronic claims systems, giving them a significant edge in customer satisfaction and operational efficiency.

YCompany has initiated the eClaims modernization program to address these challenges head-on.

### 2.2 Problem Statement

The current manual claims process at YCompany suffers from the following critical pain points:

| Pain Point | Business Impact |
|---|---|
| End-to-end manual process with paper and phone touchpoints | High operational cost; slow turnaround |
| Claim settlement paid by physical cheque | Delayed disbursement; customer dissatisfaction |
| Surveyor submits manual assessments from the field | Errors, delays, no audit trail |
| No real-time claim status visibility for customers | Customer complaints; loss of trust |
| No digital interface for partner workshops | Delayed repairs; payment disputes |
| Claims data not collected electronically | No fraud analytics; no management reporting |
| No mechanism to track adjuster or surveyor workload | Bottlenecks go undetected |

These factors have led to YCompany losing competitive edge, declining customer confidence, and higher operational overhead.

### 2.3 Stakeholders

| Stakeholder | Role in eClaims |
|---|---|
| Customer | Submits claims, tracks status, makes payments |
| Surveyor | Conducts on-site vehicle damage assessment |
| Adjuster | Reviews assessment, adjudicates claim amount |
| Case Manager | Oversees end-to-end claim processing; can delegate or override |
| Auditor | Read-only access to all claims for compliance and auditing |
| Regional Manager | Views claim processing metrics for their region |
| Top Management | Cross-region reports; strategic insights |
| Partner Workshop | Submits work orders, tracks repair progress, receives electronic payment |
| Car Rental Partner | Manages rental vehicle assignments linked to claims |
| IT / Ops Team | Deploys, monitors, and maintains the system |

---

## 3 Solution Strategy Overview

### 3.1 Approach and Guiding Principles

The proposed eClaims solution takes a **cloud-native microservices approach**, built on the .NET ecosystem and hosted on Microsoft Azure. The solution is designed to:

- Replace every manual touchpoint with a digital workflow
- Enable real-time, role-based access for all stakeholders through a unified web platform
- Decouple distinct business domains (claims, policy, payment, documents) into independently deployable services
- Provide an extensible foundation for future enhancements such as AI-driven fraud detection and predictive analytics

**Architecture Principles:**

| Principle | Application in eClaims |
|---|---|
| Design for evolution | Microservices with versioned APIs; no tight coupling between bounded contexts |
| Componentize as services | Each business domain is a separate service with its own database |
| 24x7 availability | AKS multi-zone deployment; pod auto-restart; health probes |
| Defense in depth | WAF at edge, JWT at gateway, RBAC at service, encryption at data layer |
| Electronic-first | All data interchange is digital; no paper or manual steps |
| Observable by default | Every service emits structured logs, metrics, and distributed traces |

### 3.2 As-Is vs To-Be

**As-Is (Current State):**

```
[Customer] --[phone/paper]--> [Back Office]
                                    |
                     [Manual Surveyor Assignment]
                                    |
                        [Field Surveyor submits
                         paper assessment]
                                    |
                        [Adjuster reviews on desk;
                         approves amount manually]
                                    |
                        [Cheque issued and mailed]
                                    |
                     [Workshop waits for approval;
                      payment delayed]
```

**To-Be (Proposed eClaims System):**

```
[Customer Web/App]
        |
[eClaims Platform (Cloud-hosted)]
        |
   +----+----+----+----+
   |    |    |    |    |
 [Claims][Doc][Adj][Pay][Notify]
   |                    |
[Surveyor App]    [Workshop Portal]
   |                    |
[Real-time status updates to all parties via email/SMS]
        |
[Electronic settlement; partner payments via bank transfer]
        |
[Management dashboards; fraud analytics; compliance reports]
```

---

## 4 Solution Architecture

### 4.1 Layered Architecture

The eClaims system follows a multi-tier, multi-layer architecture:

```
+==============================================================+
|                      CLIENT LAYER                            |
|  [React Web App]  [Responsive — Mobile Browser]             |
|  Customer Portal | Partner Portal | Internal Portal          |
+==========================+===================================+
                           | HTTPS / TLS 1.3
+==========================+===================================+
|                   EDGE / SECURITY LAYER                      |
|  [Azure Front Door + WAF]   [DDoS Protection Standard]      |
+==========================+===================================+
                           |
+==========================+===================================+
|                 GATEWAY / ROUTING LAYER                      |
|  [Azure API Gateway / NGINX Ingress]                        |
|  - JWT Token Validation    - Rate Limiting                  |
|  - Request Routing         - Load Balancing                 |
+==========================+===================================+
                           |
+==========================+===================================+
|             APPLICATION LAYER (Microservices)                |
|                                                              |
|  [Identity Svc]  [Claims Svc]  [Document Svc]              |
|  [Adjudication]  [Fraud Svc]   [Payment Svc]               |
|  [Notification]  [Reporting]   [Workshop Svc]              |
+==========================+===================================+
          |  REST/HTTP (sync)          | Service Bus (async)
+=========+=========+    +============+====================+
| DATA LAYER         |    |  MESSAGING LAYER               |
| [Azure SQL Server] |    |  [Azure Service Bus]           |
| [Azure Blob Storage|    |  Topics + Subscriptions        |
| [Redis Cache]      |    +================================+
+====================+
+==============================================================+
|              INFRASTRUCTURE / OBSERVABILITY LAYER            |
|  [AKS — Azure Kubernetes Service]  [Docker Containers]      |
|  [Azure DevOps CI/CD]              [Terraform IaC]          |
|  [Application Insights]            [Azure Monitor]          |
|  [Azure Key Vault]                 [Azure Log Analytics]    |
+==============================================================+
```

**Layer Descriptions:**

| Layer | Purpose |
|---|---|
| Client Layer | React-based web portals for all user roles; responsive for mobile use by field surveyors |
| Edge / Security | Azure Front Door with WAF rules; blocks OWASP Top 10 attack patterns at the perimeter |
| Gateway / Routing | Validates JWT tokens; routes requests to correct microservice; enforces rate limits |
| Application Layer | 9 independently deployable microservices, each owning its business domain |
| Data Layer | Per-service SQL Server databases; Azure Blob Storage for documents; Redis for caching |
| Messaging Layer | Azure Service Bus for asynchronous event-driven communication between services |
| Infrastructure Layer | AKS for orchestration; Azure DevOps for CI/CD; Terraform for IaC |

### 4.2 Bounded Contexts and Services

| Service | Responsibility | Key APIs |
|---|---|---|
| Identity Service | Authentication, JWT issuance, RBAC, user management | `/auth/token`, `/users`, `/roles` |
| Claims Service | FNOL intake, claim lifecycle FSM, case assignment | `/claims`, `/claims/{id}/status` |
| Document Service | Secure upload, storage in Azure Blob, OCR metadata | `/documents`, `/documents/{id}` |
| Adjudication Service | Rules-based claim valuation (NRules engine) | `/adjudications`, `/adjudications/{claimId}` |
| Fraud Detection Service | Scores each claim for fraud likelihood | `/fraud/score/{claimId}` |
| Payment Service | Initiates and tracks electronic disbursements | `/payments`, `/payments/{id}` |
| Notification Service | Sends email and SMS on claim lifecycle events | Subscribes to Service Bus; no public API |
| Reporting Service | Management dashboards; SSRS / Power BI Embedded | `/reports/processing-time`, `/reports/regional` |
| Workshop Service | Work order management, partner payment tracking | `/workshops`, `/workorders` |

**Claim Lifecycle State Machine:**

```
DRAFT --> SUBMITTED --> UNDER_REVIEW --> ADJUDICATED --> SETTLED
                             |                   |
                    PENDING_DOCUMENTS       REJECTED
                             |
                      UNDER_REVIEW
                   (on document upload)
```

### 4.3 Communication Patterns

| Pattern | Usage | Technology |
|---|---|---|
| Synchronous REST | Real-time queries (status check, policy lookup) | ASP.NET Core Web API |
| Asynchronous Messaging | Event-driven flows (claim submitted, payment triggered) | Azure Service Bus Topics |
| Saga (Choreography) | Distributed transactions across Claims, Payment, Notification | Service Bus event chain |
| Read-through Cache | Frequently read reference data (policy rules, workshop list) | Redis Cache |

**Event Catalog:**

| Event | Published By | Consumed By |
|---|---|---|
| `claim.submitted` | Claims Service | Adjudication, Notification |
| `claim.adjudicated` | Adjudication Service | Payment, Notification |
| `payment.completed` | Payment Service | Claims (mark SETTLED), Notification |
| `fraud.flagged` | Fraud Service | Adjudication, Notification |
| `document.uploaded` | Document Service | Claims (update status if docs pending) |

### 4.4 Deployment Architecture

All services are containerized with Docker and orchestrated on **Azure Kubernetes Service (AKS)**:

- **Multi-zone deployment:** AKS nodes spread across 3 Azure availability zones for high availability
- **Horizontal Pod Autoscaling (HPA):** Each service scales independently based on CPU/memory or queue depth
- **CI/CD:** Azure DevOps pipelines automate build, test, security scan, and deployment
- **Environments:** Dev (Docker Compose) -> QA (AKS minimal) -> Staging (AKS production-like) -> Production

**CI/CD Pipeline:**
```
[Git Push / PR] --> [Build + Unit Tests] --> [SAST Scan (SonarQube)]
     --> [Docker Build + Push to ACR] --> [Deploy to QA (auto)]
     --> [Integration + Smoke Tests] --> [Deploy to Staging (manual gate)]
     --> [Regression Suite] --> [Deploy to Production (manual gate)]
     --> [Health Check + Rollback on failure]
```

---

## 5 Technology Stack

### 5.1 Backend

| Concern | Technology | Justification |
|---|---|---|
| Language | C# (.NET 8) | Type-safe, high-performance, mature ecosystem; aligns with DOTNET-WEB skill |
| Web Framework | ASP.NET Core Web API | Industry-standard REST framework; minimal hosting model in .NET 8 |
| ORM | Entity Framework Core 8 | Code-first migrations; LINQ; SQL Server optimized |
| Auth | JWT Bearer + Azure AD B2C | Standards-based stateless auth; enterprise-grade identity provider |
| Rules Engine | NRules | Declarative, testable business rules for adjudication logic |
| Messaging | Azure Service Bus | Reliable async messaging; dead-letter queues; geo-redundancy |
| Caching | Redis (StackExchange.Redis) | Low-latency distributed cache for session and reference data |
| Resilience | Polly | Circuit breaker, retry, timeout policies on inter-service calls |

### 5.2 Frontend

| Concern | Technology | Justification |
|---|---|---|
| Language | TypeScript / JavaScript (ES2022) | Strong typing reduces runtime errors |
| UI Framework | React 18 | Component-based; large community; supports responsive design |
| Styling | CSS3 / SASS + Bootstrap 5 | Responsive grid; accessible components; field surveyor mobile use |
| Markup | HTML5 | Semantic, accessible |
| HTTP Client | Axios | Promise-based; interceptor support for JWT refresh |
| State Management | Redux Toolkit | Predictable state for complex multi-step claim forms |

### 5.3 Infrastructure

| Concern | Technology |
|---|---|
| Containerization | Docker |
| Orchestration | Azure Kubernetes Service (AKS) |
| Ingress | NGINX Ingress Controller |
| CI/CD | Azure DevOps Pipelines |
| IaC | Terraform + ARM Templates |
| Secret Management | Azure Key Vault |
| Relational Database | Azure SQL Server (per-service) |
| Document Storage | Azure Blob Storage |
| Search | Azure Cognitive Search |
| Monitoring | Azure Application Insights + Azure Monitor |
| Logging | Serilog -> Azure Log Analytics |
| Distributed Tracing | OpenTelemetry + Application Insights |
| Registry | Azure Container Registry (ACR) |

---

## 6 Non-Functional Requirements Coverage

| NFR | Requirement | Target | Architectural Response |
|---|---|---|---|
| Availability | System must be up 24x7; self-healing on crash | 99.9% uptime | AKS multi-zone; pod liveness/readiness probes; auto-restart |
| Response Time | 99% of requests completed in < 5000ms | P95 < 500ms | Redis caching; async operations; DB indexing; CDN for static assets |
| Scalability | Handle increased future load flexibly | 3x peak without re-architecture | HPA on AKS; Azure Service Bus elasticity; per-service scaling |
| Security | OWASP Top 10 compliance | Zero critical vulnerabilities | WAF + JWT + RBAC + input validation + SAST/DAST in pipeline |
| Reliability | System should be reliable | RTO < 1 hr; RPO < 15 min | Blue-green deployments; Azure SQL geo-replication; Service Bus geo-redundancy |
| Observability | Monitor, maintain, and debug any error | 100% trace coverage | OpenTelemetry; Application Insights; structured JSON logging with correlation IDs |
| Testability | Must be testable | > 80% code coverage | Clean architecture; dependency injection; unit + integration + contract tests |
| Configurability | Role permissions changeable without code | No deployment for role changes | RBAC via Azure AD / policy config; feature flags |
| Deployment | Support on-premise and cloud with auto-scaling | Cloud-primary; on-prem ready | Containerized with Docker; Kubernetes works on-prem (AKS Arc) |
| Data Security | Encryption for sensitive data at rest | AES-256 | SQL TDE; column-level encryption for PII; Azure Blob server-side encryption |
| Non-repudiation | Handle fraudulent claims | Audit trail for all actions | Immutable `ClaimStatusHistory` table; Azure Monitor activity logs |
| Multi-language | English only | N/A | No i18n required; single locale |

---

## 7 Performance and Scalability

### 7.1 Performance Strategy

| Technique | Applied Where |
|---|---|
| Redis distributed cache | Policy reference data, workshop lists, user session data |
| Database read replicas | Reporting queries routed to read replica to offload primary |
| Asynchronous processing | Fraud scoring and notification dispatched async via Service Bus |
| Pagination on all list APIs | No unbounded queries; all collection endpoints accept `page` + `size` |
| Index strategy | Composite indexes on `ClaimId`, `CustomerId`, `Status`, `SubmittedAt` |
| CDN for static assets | Azure Front Door CDN caches React bundle, images, CSS |

### 7.2 Scalability Strategy

```
Load Spike Scenario:
  - Black Friday / storm event triggers 5x normal claim submissions
  - HPA detects CPU > 70% on Claims Service pods
  - New pods spin up in < 60 seconds
  - Azure Service Bus absorbs burst; downstream services consume at own pace
  - Redis cluster handles session and cache load
  - AKS cluster autoscaler adds nodes if pod count exceeds node capacity
```

| Scaling Dimension | Mechanism | Trigger |
|---|---|---|
| Horizontal pod scale-out | HPA | CPU > 70% or queue depth > 500 |
| Node scale-out | AKS Cluster Autoscaler | Pending pods > 5 minutes |
| Database scale-out | Azure SQL read replicas | Reporting load |
| Message throughput | Service Bus auto-partition | Partition per region |

### 7.3 SLI / SLO Definitions

| Service | SLI | SLO |
|---|---|---|
| Claims API | % requests completing < 500ms with 2xx | 99.5% |
| Document Upload | % uploads completing < 3s | 99% |
| Payment Initiation | % payments initiated within 1 min of approval | 99.9% |
| Notification Delivery | % notifications delivered within 5 min | 99% |

---

## 8 Assumptions and Scope

### 8.1 In Scope

- Auto insurance claims processing end-to-end
- Customer portal (FNOL submission, status tracking, document upload, electronic payment)
- Internal portal (Adjuster, Surveyor, Case Manager, Auditor)
- Partner workshop portal (work orders, repair status, payment tracking)
- Car rental partner integration (vehicle selection from customer portal)
- Alert and notification system (email and SMS for all claim lifecycle events)
- Reporting and management dashboards (Adjuster, Regional Manager, Top Management)
- Document management system (upload, archive, 7-year retention)
- Role-based access control for all users
- Fraud detection (rule-based scoring)
- Full CI/CD pipeline and infrastructure as code

### 8.2 Out of Scope

- Term and life insurance claims (auto only in this phase)
- Native mobile application (responsive web covers mobile in Phase 1)
- Mainframe or legacy policy system migration
- Claims for vehicles outside the US
- Multi-lingual support (English only per NFR)
- AI/ML-based fraud detection (rule-based in Phase 1; ML is Phase 2)
- Ad-hoc report builder (pre-defined reports only)
- Chatbot or virtual assistant for claims intake
- Physical or hybrid on-premise deployment (cloud-first; on-prem via AKS Arc is Phase 3)

### 8.3 Assumptions

| ID | Assumption |
|---|---|
| A01 | YCompany has an existing Policy Management System that exposes REST APIs for policy and coverage data. |
| A02 | Azure is the target cloud platform; the solution is designed and optimized for Azure services. |
| A03 | All claim processing is for US-based vehicles in USD currency. |
| A04 | The surveyor and adjuster use mobile browsers in the field; native app is not required. |
| A05 | SMS notifications are delivered via Azure Communication Services or Twilio. |
| A06 | Electronic payments to customers and workshops are via bank transfer (ACH); physical cheques are eliminated. |
| A07 | Partner workshops and car rental partners are onboarded with separate credentials; SSO is not required in Phase 1. |
| A08 | Fraud detection is rule-based in Phase 1; ML inference is a Phase 2 enhancement. |
| A09 | Document retention is 7 years for compliance; Azure Purview governs retention policies. |
| A10 | Peak concurrent load is 10,000 users; peak daily claims volume is 10,000 claims/day. |
| A11 | Average document size is 5 MB; maximum single file upload is 10 MB. |
| A12 | Reports are pre-defined (processing time, regional claims, fraud rate); ad-hoc query is not required. |
| A13 | YCompany will provide UAT resources (business users) for 2 UAT cycles of 2 weeks each. |
| A14 | Car rental partner provides an API for vehicle availability and booking confirmation. |
| A15 | The identity provider is Azure AD B2C; internal users authenticate via corporate Azure AD. |

---

## 9 Glossary

| Term | Definition |
|---|---|
| FNOL | First Notice of Loss — the initial report filed by a customer to begin the claims process |
| Adjuster | Insurance professional who investigates and valuates a claim |
| Surveyor | Field agent who physically inspects vehicle damage and submits an assessment |
| Case Manager | Senior insurance staff who oversees claim processing and can delegate or override |
| Auditor | Read-only stakeholder who reviews claims for compliance purposes |
| Work Order | Document submitted by a workshop detailing repair work and estimated cost |
| WAF | Web Application Firewall — filters malicious HTTP traffic |
| AKS | Azure Kubernetes Service — managed Kubernetes orchestration on Azure |
| HPA | Horizontal Pod Autoscaler — automatically scales pod count based on metrics |
| JWT | JSON Web Token — compact, self-contained token for stateless authentication |
| RBAC | Role-Based Access Control — permissions defined by role, not individual user |
| TDE | Transparent Data Encryption — encrypts SQL Server data files at rest |
| PII | Personally Identifiable Information |
| SLI | Service Level Indicator — a quantitative measure of service behavior |
| SLO | Service Level Objective — target value for an SLI |
| RTO | Recovery Time Objective — maximum acceptable downtime after an incident |
| RPO | Recovery Point Objective — maximum acceptable data loss after an incident |
| SAST | Static Application Security Testing |
| DAST | Dynamic Application Security Testing |
| IaC | Infrastructure as Code |
| ACR | Azure Container Registry |
| OCR | Optical Character Recognition — extracts text data from uploaded documents |
| NRules | Open-source .NET rules engine used for adjudication business logic |
| DAR | Decision Analysis and Resolution — structured decision-making document |

---

## Appendix A: References

### A.1 Internal References

1. eClaims Case Study — Promotion Assignment Document (YCompany — Insurance — Senior Staff Engineer)
2. MSAG Diagram Preparation Guidelines v1.1 — Nagarro Microsoft Architecture Group
3. COE Estimates Template v2.0 — Nagarro Architecture and Solutioning COE
4. DAR Template — Nagarro MSAG

### A.2 External References

1. Microsoft Azure Architecture Center — https://learn.microsoft.com/en-us/azure/architecture/
2. ASP.NET Core Documentation — https://learn.microsoft.com/en-us/aspnet/core/
3. Azure Kubernetes Service Best Practices — https://learn.microsoft.com/en-us/azure/aks/best-practices
4. OWASP Top 10 — https://owasp.org/www-project-top-ten/
5. NRules Documentation — https://github.com/NRules/NRules
6. Azure Service Bus Documentation — https://learn.microsoft.com/en-us/azure/service-bus-messaging/
7. OpenTelemetry .NET — https://opentelemetry.io/docs/instrumentation/net/
8. Entity Framework Core Documentation — https://learn.microsoft.com/en-us/ef/core/

---

## Revision History

| Version | Date | Author/Contributor | Comments |
|---------|------|--------------------|----------|
| 0.1 | [dd-mm-yyyy] | [name/name] | [comments] |
|  |  |  |  |