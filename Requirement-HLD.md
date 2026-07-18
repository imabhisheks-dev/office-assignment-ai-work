# High Level Design (HLD)
## eClaims - Insurance Management Platform
**Assignment:** Staff Engineer to Senior Staff Engineer Promotion
**Skill Genus:** 3.3-DOTNET-WEB
**Author:** Abhishek Singh

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Business Context](#2-business-context)
3. [Architecture Goals and Principles](#3-architecture-goals-and-principles)
4. [System Overview](#4-system-overview)
5. [High-Level Architecture](#5-high-level-architecture)
6. [Component Descriptions](#6-component-descriptions)
7. [Technology Stack](#7-technology-stack)
8. [Deployment Architecture](#8-deployment-architecture)
9. [Network Architecture](#9-network-architecture)
10. [Security Architecture](#10-security-architecture)
11. [Integration Architecture](#11-integration-architecture)
12. [Non-Functional Requirements](#12-non-functional-requirements)
13. [Compliance and Regulatory](#13-compliance-and-regulatory)
14. [Monitoring and Alerting Strategy](#14-monitoring-and-alerting-strategy)
15. [Risks and Mitigations](#15-risks-and-mitigations)
16. [Architecture Decision Records](#16-architecture-decision-records)
17. [Glossary](#17-glossary)

---

## 1. Executive Summary

The **eClaims Insurance Management Platform** is a cloud-native, microservices-based solution designed to digitize and automate the end-to-end insurance claims lifecycle. The platform enables claimants, insurance agents, claims adjusters, and administrators to interact through a unified digital channel, reducing claim settlement time, minimizing fraud, and improving customer satisfaction.

The system is built on the **.NET ecosystem** (ASP.NET Core, C#) following a **microservices architecture** pattern, deployed on **Azure** using containerized workloads orchestrated by **Docker/Kubernetes**, with a **React/JavaScript** front-end.

---

## 2. Business Context

### 2.1 Problem Statement
Insurance companies rely on manual, paper-heavy claims processes that result in:
- High operational costs due to manual adjudication
- Slow cycle times (average 30+ days per claim)
- Difficulty detecting fraudulent claims at scale
- Poor customer experience with no real-time status visibility
- Inconsistent data across policy, claims, and billing systems

### 2.2 Proposed Solution
eClaims digitizes the complete claim lifecycle:

| Phase | Capability |
|---|---|
| Submission | Digital FNOL (First Notice of Loss) via web/mobile |
| Intake | Automated claim intake, document upload, OCR |
| Assessment | Rules-based and ML-assisted adjudication |
| Approval | Multi-level approval workflow |
| Settlement | Automated payment disbursement |
| Analytics | Real-time dashboards and fraud indicators |

### 2.3 Stakeholders

| Role | Responsibility |
|---|---|
| Claimant | Submits and tracks claims |
| Insurance Agent | Assists claimants, manages policy |
| Claims Adjuster | Reviews, investigates, adjudicates claims |
| Fraud Analyst | Identifies suspicious patterns |
| Administrator | Manages users, rules, and configurations |
| Finance Team | Handles payment approvals and reconciliation |

---

## 3. Architecture Goals and Principles

### 3.1 Architecture Goals
- **Availability:** 99.9% uptime SLA for all critical claim-processing services
- **Scalability:** Support 10,000+ concurrent users and 1 million claims/year
- **Security:** OWASP Top 10 compliance, PII data encryption, role-based access
- **Maintainability:** Independent deployability of each microservice
- **Observability:** Centralized logging, distributed tracing, and alerting

### 3.2 Architecture Principles

| Principle | Decision |
|---|---|
| Loose coupling | Microservices communicate via REST APIs and async messaging |
| Single Responsibility | Each service owns one bounded context |
| API-First | All services expose versioned RESTful APIs |
| Defense in depth | Multiple security layers (WAF, API Gateway, service-level auth) |
| Infrastructure as Code | All infra defined via Terraform/ARM templates |
| Fail fast | Circuit breakers and bulkheads on all inter-service calls |
| Observability by default | Every service emits structured logs and distributed traces |

---

## 4. System Overview

### 4.1 Domain Bounded Contexts

```
+-------------------+     +-------------------+     +-------------------+
|   Policy Domain   |     |   Claims Domain   |     |  Payment Domain   |
|-------------------|     |-------------------|     |-------------------|
| PolicyService     |     | ClaimsService     |     | PaymentService    |
| CoverageService   |     | AdjudicationSvc   |     | DisbursementSvc   |
+-------------------+     | DocumentService   |     +-------------------+
                          | FraudService      |
+-------------------+     +-------------------+     +-------------------+
|   Identity Domain |                               | Notification Svc  |
|-------------------|                               |-------------------|
| AuthService       |                               | EmailService      |
| UserService       |                               | SMSService        |
+-------------------+                               +-------------------+
```

### 4.2 Key User Journeys

1. **Claim Submission:** Claimant logs in -> fills FNOL form -> uploads documents -> receives claim ID
2. **Claim Assessment:** Adjuster reviews documents -> runs fraud checks -> makes adjudication decision
3. **Claim Settlement:** Finance approves payment -> disbursement triggered -> claimant notified
4. **Status Tracking:** Claimant checks real-time status at any point in the lifecycle

---

## 5. High-Level Architecture

### 5.1 Layered Architecture Diagram

```
+======================================================================+
|                         CLIENT LAYER                                 |
|   [Web Browser (React/JS/HTML5/CSS)]   [Mobile App (future)]        |
+======================================+===============================+
                                       |
                               HTTPS / TLS 1.3
                                       |
+======================================+===============================+
|                      GATEWAY / EDGE LAYER                           |
|   [Azure Front Door / WAF]   [Azure API Gateway]  [NGINX Ingress]   |
|   - Rate Limiting             - Auth Token Validation               |
|   - SSL Termination           - Request Routing                     |
|   - DDoS Protection           - Load Balancing                      |
+======================================+===============================+
                                       |
+======================================+===============================+
|                    APPLICATION LAYER (Microservices)                |
|                                                                      |
|  +------------------+  +------------------+  +------------------+  |
|  | Identity Service |  |  Policy Service  |  | Claims Service   |  |
|  | (ASP.NET Core)   |  | (ASP.NET Core)   |  | (ASP.NET Core)   |  |
|  +------------------+  +------------------+  +------------------+  |
|  +------------------+  +------------------+  +------------------+  |
|  | Document Service |  | Adjudication Svc |  | Fraud Service    |  |
|  | (ASP.NET Core)   |  | (ASP.NET Core)   |  | (ASP.NET Core)   |  |
|  +------------------+  +------------------+  +------------------+  |
|  +------------------+  +------------------+                        |
|  | Payment Service  |  | Notification Svc |                        |
|  | (ASP.NET Core)   |  | (ASP.NET Core)   |                        |
|  +------------------+  +------------------+                        |
+======================================================================+
                    |                         |
          Sync (REST/HTTP)          Async (Azure Service Bus)
                    |                         |
+======================================+===============================+
|                      DATA LAYER                                      |
|  [SQL Server (per-service DB)]  [Azure Blob Storage (Documents)]    |
|  [Redis Cache]                  [Azure Cognitive Search (FTS)]      |
+======================================================================+
                                       |
+======================================+===============================+
|                   OBSERVABILITY & INFRA LAYER                       |
|  [Azure Application Insights]  [Azure Monitor]  [Azure Key Vault]  |
|  [Azure DevOps CI/CD]          [Terraform IaC]  [Docker / AKS]    |
+======================================================================+
```

### 5.2 Communication Patterns

| Pattern | Used When | Technology |
|---|---|---|
| Synchronous REST | Real-time data queries (claim status, policy lookup) | ASP.NET Core Web API |
| Asynchronous Messaging | Event-driven workflows (claim submitted, payment triggered) | Azure Service Bus (Topics/Subscriptions) |
| Request/Response Cache | Frequently read, rarely updated data (policy rules) | Redis Cache |
| Saga Pattern | Distributed transactions (claim + payment + notification) | Choreography via Service Bus |

---

## 6. Component Descriptions

### 6.1 Identity Service
- **Responsibility:** Authentication, authorization, user management
- **Tech:** ASP.NET Core + IdentityServer4 / Azure AD B2C
- **Key APIs:** Login, Register, Token Refresh, Role Management
- **Security:** JWT Bearer tokens, refresh token rotation, MFA support

### 6.2 Policy Service
- **Responsibility:** Manages insurance policies, coverage types, endorsements
- **Tech:** ASP.NET Core Web API + Entity Framework Core + SQL Server
- **Key APIs:** GetPolicy, GetCoverage, ValidateCoverage
- **Integration:** Queried by Claims Service during claim intake to validate coverage

### 6.3 Claims Service
- **Responsibility:** Core FNOL intake, claim lifecycle management, status transitions
- **Tech:** ASP.NET Core Web API + Entity Framework Core + SQL Server
- **State Machine:** SUBMITTED -> UNDER_REVIEW -> PENDING_DOCUMENTS -> ADJUDICATED -> SETTLED / REJECTED
- **Key APIs:** SubmitClaim, UpdateClaim, GetClaimStatus, ListClaims

### 6.4 Document Service
- **Responsibility:** Secure upload, storage, retrieval of claim-related documents
- **Tech:** ASP.NET Core + Azure Blob Storage + Azure Cognitive Services (OCR)
- **Key APIs:** UploadDocument, GetDocument, ExtractDocumentData
- **Security:** SAS token-based access, virus scanning on upload, encryption at rest

### 6.5 Adjudication Service
- **Responsibility:** Applies business rules to determine claim validity and settlement amount
- **Tech:** ASP.NET Core + Rules Engine (custom or Windows Workflow / NRules)
- **Key APIs:** AdjudicateClaim, GetAdjudicationDecision, OverrideDecision
- **Integration:** Calls Fraud Service before finalizing decision

### 6.6 Fraud Detection Service
- **Responsibility:** Scores each claim for fraud likelihood using rule-based and ML models
- **Tech:** ASP.NET Core Web API + Azure ML (inference endpoint)
- **Key APIs:** ScoreClaim, GetFraudAlerts
- **Output:** Fraud risk score (0-100) and flag indicators returned to Adjudication Service

### 6.7 Payment Service
- **Responsibility:** Initiates and tracks claim settlement payments
- **Tech:** ASP.NET Core + SQL Server + Azure Service Bus
- **Key APIs:** InitiatePayment, GetPaymentStatus, CancelPayment
- **Pattern:** Saga orchestration with Adjudication and Notification services

### 6.8 Notification Service
- **Responsibility:** Sends email, SMS, and in-app notifications at claim lifecycle events
- **Tech:** ASP.NET Core + Azure Communication Services (email/SMS)
- **Trigger:** Subscribes to claim and payment events via Azure Service Bus

---

## 7. Technology Stack

### 7.1 Backend

| Layer | Technology | Justification |
|---|---|---|
| Language | C# (.NET 8) | Type-safe, high-performance, mature ecosystem |
| Web Framework | ASP.NET Core Web API | Industry-standard REST API framework |
| ORM | Entity Framework Core 8 | Code-first migrations, LINQ support, SQL Server optimized |
| Auth | JWT + Azure AD B2C | Standards-compliant, enterprise-grade identity |
| Messaging | Azure Service Bus | Reliable async messaging, dead-letter queues |
| Caching | Redis (StackExchange.Redis) | Low-latency distributed cache |
| Rules Engine | NRules | Declarative business rules, testable, decoupled |

### 7.2 Frontend

| Layer | Technology | Justification |
|---|---|---|
| Language | JavaScript (ES2022) / TypeScript | Strong typing, ecosystem alignment |
| UI Framework | React 18 | Component-based, reusable, large community |
| Styling | CSS3 / SASS, Bootstrap 5 | Responsive, accessible UI components |
| Markup | HTML5 | Semantic, accessible markup |
| HTTP Client | Axios | Promise-based, interceptor support for auth tokens |
| State | Redux Toolkit | Predictable state management for complex UI flows |

### 7.3 Infrastructure

| Concern | Technology |
|---|---|
| Containerization | Docker |
| Orchestration | Azure Kubernetes Service (AKS) |
| Ingress | NGINX Ingress Controller |
| CI/CD | Azure DevOps Pipelines |
| IaC | Terraform / ARM Templates |
| Secret Management | Azure Key Vault |
| Database | Azure SQL Server (per-service) |
| Storage | Azure Blob Storage |
| Monitoring | Azure Application Insights + Azure Monitor |
| Logging | Serilog -> Azure Log Analytics |
| Distributed Tracing | OpenTelemetry + Application Insights |

---

## 8. Deployment Architecture

### 8.1 Environment Strategy

| Environment | Purpose | Scale |
|---|---|---|
| Development | Local developer testing | Docker Compose |
| QA | Integration and regression testing | AKS (minimal) |
| Staging | Pre-production UAT | AKS (production-like) |
| Production | Live system | AKS (auto-scaled) |

### 8.2 AKS Cluster Layout

```
AKS Cluster (Production)
|
+-- Namespace: eclaims-identity
|     [identity-service Deployment]  [Redis StatefulSet]
|
+-- Namespace: eclaims-policy
|     [policy-service Deployment]    [SQL Server (Azure managed)]
|
+-- Namespace: eclaims-claims
|     [claims-service Deployment]    [adjudication-service Deployment]
|     [fraud-service Deployment]     [document-service Deployment]
|
+-- Namespace: eclaims-payments
|     [payment-service Deployment]   [notification-service Deployment]
|
+-- Namespace: eclaims-ingress
      [NGINX Ingress Controller]     [Cert-Manager (TLS)]
```

### 8.3 CI/CD Pipeline (Azure DevOps)

```
[Git Push] -> [PR Validation Pipeline]
               |-- dotnet build
               |-- dotnet test (unit + integration)
               |-- SonarQube SAST scan
               |-- Docker image build
               |-- Image push to Azure Container Registry
               |-- Helm chart lint
               v
            [Merge to main] -> [CD Pipeline]
               |-- Deploy to QA (auto)
               |-- Run smoke tests
               |-- Deploy to Staging (manual gate)
               |-- Run regression suite
               |-- Deploy to Production (manual gate)
               |-- Health check probe
```

---

## 9. Network Architecture

### 9.1 Azure Virtual Network Layout

```
Azure Region: Central India (primary) | South India (DR)
+======================================================================+
|  Virtual Network: eclaims-vnet (10.0.0.0/16)                        |
|                                                                      |
|  +---------------------------+   +-------------------------------+   |
|  | Subnet: agw-subnet        |   | Subnet: aks-system-subnet     |   |
|  | 10.0.1.0/24               |   | 10.0.2.0/24                   |   |
|  | [Azure Application Gateway|   | [AKS system node pool]        |   |
|  |  / WAF]                   |   +-------------------------------+   |
|  +---------------------------+                                        |
|                                  +-------------------------------+   |
|  +---------------------------+   | Subnet: aks-user-subnet       |   |
|  | Subnet: pe-subnet         |   | 10.0.3.0/24                   |   |
|  | 10.0.4.0/24               |   | [AKS user workload pods]      |   |
|  | [Private Endpoints]:      |   +-------------------------------+   |
|  |  - Azure SQL Server       |                                        |
|  |  - Azure Service Bus      |   +-------------------------------+   |
|  |  - Redis Cache            |   | Subnet: bastion-subnet        |   |
|  |  - Key Vault              |   | 10.0.5.0/24                   |   |
|  |  - Blob Storage           |   | [Azure Bastion Host]          |   |
|  +---------------------------+   +-------------------------------+   |
+======================================================================+

[Public Internet] --> [Azure Front Door] --> [App Gateway WAF] --> [AKS Ingress]
                                                                        |
                                                       (all internal traffic stays
                                                        within VNet via Private Endpoints)
```

### 9.2 Network Security Groups (NSG) Rules

| NSG | Direction | Priority | Source | Destination | Port | Action |
|---|---|---|---|---|---|---|
| agw-nsg | Inbound | 100 | Internet | agw-subnet | 443 | Allow |
| agw-nsg | Inbound | 200 | GatewayManager | agw-subnet | 65200-65535 | Allow |
| agw-nsg | Outbound | 100 | agw-subnet | aks-user-subnet | 8080 | Allow |
| aks-nsg | Inbound | 100 | agw-subnet | aks-user-subnet | 8080 | Allow |
| aks-nsg | Inbound | 4096 | Any | aks-user-subnet | Any | Deny |
| pe-nsg | Inbound | 100 | aks-user-subnet | pe-subnet | 1433,5671,6379,443 | Allow |

### 9.3 DNS Resolution
- All private endpoints register in Private DNS Zones (`privatelink.database.windows.net`, etc.)
- AKS pods resolve service names via CoreDNS -> Azure Private DNS
- No public endpoints exposed for any data tier resource

---

## 10. Security Architecture

### 10.1 Security Layers

| Layer | Control |
|---|---|
| Edge | Azure Front Door WAF, DDoS Protection Standard |
| Gateway | API Gateway JWT validation, rate limiting, IP allowlisting |
| Transport | TLS 1.3 enforced on all channels |
| Application | JWT Bearer auth, RBAC, input validation, output encoding |
| Data | AES-256 encryption at rest, TDE on SQL Server |
| Secrets | Azure Key Vault for all credentials and connection strings |
| Container | Non-root containers, read-only filesystem where possible |

### 10.2 Authentication and Authorization Flow

```
[User] -> [React UI] -> POST /auth/token -> [Identity Service]
            <-- JWT (access 15min + refresh 7d) --
[User] -> [API Gateway] (validates JWT signature + expiry)
         -> routes to microservice with user claims in headers
[Microservice] -> extracts UserId, Roles from claims
               -> enforces policy-based authorization
```

### 10.3 RBAC Roles

| Role | Permissions |
|---|---|
| Claimant | Submit/view own claims, upload documents |
| Agent | View assigned policyholder claims, assist submission |
| Adjuster | Review, adjudicate, request more documents |
| Fraud Analyst | View fraud scores, flag/escalate claims |
| Finance | Approve/reject payment instructions |
| Administrator | Full system access, user/role management |

### 10.4 PII Data Handling
- All PII fields (SSN, date of birth, bank account) stored encrypted using column-level encryption
- PII masked in logs (structured logging with destructuring policies)
- Data retention policies enforced via automated purge jobs

---

## 11. Integration Architecture

### 11.1 External Integrations

| System | Integration Type | Purpose |
|---|---|---|
| Azure AD B2C | OAuth 2.0 / OIDC | External identity provider |
| Payment Gateway (e.g., Stripe/Razorpay) | REST over HTTPS | Payment disbursement |
| Hospital/Garage Networks | REST / SFTP | Cashless claim verification |
| Regulatory Reporting Portal | Batch File / REST | Statutory reporting |
| SMS/Email Provider | Azure Communication Services | Customer notifications |

### 11.2 Event Catalog (Service Bus Topics)

| Topic | Publisher | Subscribers |
|---|---|---|
| claim.submitted | ClaimsService | AdjudicationService, NotificationService |
| claim.adjudicated | AdjudicationService | PaymentService, NotificationService |
| payment.initiated | PaymentService | NotificationService, FinanceService |
| payment.completed | PaymentService | ClaimsService, NotificationService |
| fraud.flagged | FraudService | AdjudicationService, NotificationService |

---

## 12. Non-Functional Requirements

| NFR | Target | Approach |
|---|---|---|
| Availability | 99.9% | AKS multi-zone deployment, health probes, circuit breakers |
| Response Time (P95) | < 500ms | Redis cache, async where possible, DB indexing |
| Throughput | 500 req/sec sustained | Horizontal pod autoscaling (HPA) on AKS |
| RTO (Recovery Time Objective) | < 1 hour | Blue-green deployment, automated rollback |
| RPO (Recovery Point Objective) | < 15 minutes | Azure SQL geo-replication, Service Bus geo-redundancy |
| Security | OWASP Top 10 compliant | SAST (SonarQube), DAST (OWASP ZAP in pipeline) |
| Scalability | 3x peak without re-architecture | Microservices + HPA + Azure Service Bus elasticity |
| Observability | 100% trace coverage | OpenTelemetry instrumentation on all services |

---

## 13. Compliance and Regulatory

### 13.1 Insurance Regulatory Authority of India (IRDAI)
- All claim data must be retained for a minimum of **7 years** per IRDAI regulations
- Claim settlement must be completed within **30 days** of receipt of final document (Motor, Health) or **90 days** (Life)
- Claimant must receive written acknowledgment within **3 working days** of claim submission
- Repudiation letters must include the specific clause cited for rejection

### 13.2 Data Protection (IT Act / DPDP Act 2023)
- Claimant PII is classified as **Sensitive Personal Data or Information (SPDI)**
- Data must not leave Indian shores — all Azure resources pinned to **Central India / South India** regions
- Consent must be captured and stored at claim submission time
- Right to erasure: soft-delete with anonymization after retention period

### 13.3 Compliance Controls in the Platform

| Requirement | Control | Where |
|---|---|---|
| Audit trail | ClaimStatusHistory + immutable audit log | Claims DB + Azure Monitor |
| Data retention | Automated purge jobs with 7-year TTL | Azure Data Factory / SQL Agent |
| Consent capture | Consent flag + timestamp in Users table | Identity Service DB |
| Repudiation reason | Mandatory field in AdjudicationDecisions | Claims Service API |
| Acknowledgment SLA | Event-triggered notification within 3 days | Notification Service |
| Data residency | Azure Policy enforcing allowed regions | Azure Policy |

---

## 14. Monitoring and Alerting Strategy

### 14.1 Observability Pillars

| Pillar | Tool | Detail |
|---|---|---|
| Metrics | Azure Monitor + Prometheus | CPU, memory, request rate, error rate, queue depth |
| Logs | Serilog -> Azure Log Analytics | Structured JSON logs with correlation IDs |
| Traces | OpenTelemetry -> Application Insights | Distributed traces across all service hops |
| Dashboards | Azure Workbooks | Per-service SLI dashboards, claims funnel, fraud rate |
| Alerting | Azure Monitor Alert Rules | PagerDuty/Teams channel on critical alerts |

### 14.2 Key Metrics and Alert Thresholds

| Metric | Warning Threshold | Critical Threshold | Response |
|---|---|---|---|
| HTTP 5xx rate | > 1% over 5 min | > 5% over 5 min | Page on-call, check service logs |
| P95 response time | > 800ms | > 2s | Investigate slow queries, cache misses |
| Claim processing queue depth | > 500 messages | > 2000 messages | Scale adjudication service pods |
| Payment failure rate | > 2% | > 10% | Engage payment gateway support |
| Fraud score anomaly | N/A | > 20% high-risk claims in 1h | Engage fraud team, pause auto-approval |
| DB connection pool exhausted | > 80% | > 95% | Scale service or increase pool size |

### 14.3 Claims Funnel Dashboard
```
Submitted (today) -> Under Review -> Adjudicated -> Settled
     1,240               980              870           820
      100%               79%              70%           66%

Drop-off at each stage is monitored; anomalies trigger a Slack alert
to the Claims Operations team.
```

### 14.4 SLI / SLO Definitions

| Service | SLI | SLO |
|---|---|---|
| Claims API | % of requests completing < 500ms with 2xx | 99.5% |
| Document Upload | % of uploads completing < 3s | 99% |
| Payment Initiation | % of payments initiated within 1 min of approval | 99.9% |
| Notification Delivery | % of notifications delivered within 5 min | 99% |

---

## 15. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Service dependency failure | Medium | High | Circuit breaker (Polly), graceful degradation |
| Database contention under load | Medium | High | Connection pooling, read replicas, caching |
| Fraudulent claim surge | Medium | High | Async fraud scoring, automated flagging, human review queue |
| Data breach via API | Low | Critical | API Gateway auth, input validation, WAF, pen-testing |
| Deployment failure in production | Low | High | Blue-green deploys, automated smoke tests, instant rollback |
| Key Vault outage | Low | High | Local secret cache with short TTL, fallback secrets store |
| Regulatory non-compliance | Low | Critical | Compliance checklist in every release gate, quarterly audits |
| Data residency violation | Low | Critical | Azure Policy deny-list for non-Indian regions |

---

## 16. Architecture Decision Records

### ADR-001: Microservices over Monolith
- **Status:** Accepted
- **Context:** Insurance claims involve distinct bounded contexts (policy, claims, payment, fraud) each with different scalability and team ownership needs.
- **Decision:** Adopt microservices architecture with one service per bounded context.
- **Consequences:** Higher operational complexity (mitigated by AKS + DevOps automation); enables independent deploy and scale per service.

### ADR-002: Choreography Saga over Orchestration Saga
- **Status:** Accepted
- **Context:** Claim lifecycle spans multiple services (Claims -> Adjudication -> Payment -> Notification).
- **Decision:** Use **choreography** via Azure Service Bus topics rather than a central orchestrator.
- **Consequences:** Each service reacts to events autonomously; no single point of failure; harder to visualize end-to-end flow (mitigated by distributed tracing).

### ADR-003: Per-Service Database over Shared Database
- **Status:** Accepted
- **Context:** Shared DB creates coupling between services and limits independent schema evolution.
- **Decision:** Each microservice owns its own SQL Server database. Cross-service data access only via API or events.
- **Consequences:** No cross-service JOINs (handled via data projection / read models); eventual consistency accepted.

### ADR-004: SQL Server over NoSQL for Claims Data
- **Status:** Accepted
- **Context:** Claims data requires ACID transactions, complex queries, and regulatory audit trails.
- **Decision:** Use Azure SQL Server (relational) for all transactional stores. Azure Blob Storage for documents.
- **Consequences:** Strong consistency and auditability; scaling requires read replicas rather than horizontal sharding.

### ADR-005: JWT over Session-Based Auth
- **Status:** Accepted
- **Context:** Microservices architecture needs stateless auth that works across services without shared session store.
- **Decision:** JWT Bearer tokens (15-minute access token + 7-day refresh token with rotation).
- **Consequences:** Stateless; tokens cannot be individually revoked before expiry (mitigated by short TTL + refresh token rotation + revocation list in Redis).

### ADR-006: NGINX Ingress over Azure API Management
- **Status:** Accepted
- **Context:** Need lightweight, cost-effective ingress within AKS cluster for internal service routing.
- **Decision:** NGINX Ingress Controller for internal routing; Azure Front Door at the edge.
- **Consequences:** Less managed than APIM; team owns ingress config via Helm; acceptable given team's DevOps maturity.

---

## 17. Glossary

| Term | Definition |
|---|---|
| FNOL | First Notice of Loss - the initial report filed to begin a claim |
| ADR | Architecture Decision Record - a document capturing a key architectural decision |
| DAR | Decision Analysis and Resolution - structured decision-making technique |
| MSAG | Microservices Architecture Guide - internal diagram standard |
| IRDAI | Insurance Regulatory and Development Authority of India |
| SPDI | Sensitive Personal Data or Information (under IT Act 2000) |
| DPDP | Digital Personal Data Protection Act 2023 |
| SLI | Service Level Indicator - a measured metric (e.g., request latency) |
| SLO | Service Level Objective - a target value for an SLI |
| SLA | Service Level Agreement - contractual commitment derived from SLOs |
| RTO | Recovery Time Objective - max acceptable downtime after an incident |
| RPO | Recovery Point Objective - max acceptable data loss after an incident |
| WAF | Web Application Firewall |
| AKS | Azure Kubernetes Service |
| HPA | Horizontal Pod Autoscaler |
| CQRS | Command Query Responsibility Segregation |
| EF Core | Entity Framework Core - .NET ORM |
| PII | Personally Identifiable Information |
| TDE | Transparent Data Encryption |
| OCR | Optical Character Recognition - used in Document Service for data extraction |
| SAST | Static Application Security Testing |
| DAST | Dynamic Application Security Testing |

---

*Document Version: 1.0 | Date: July 2026 | Status: Draft for Panel Review*
