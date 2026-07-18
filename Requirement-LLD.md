# Low Level Design (LLD)
## eClaims - Insurance Management Platform
**Assignment:** Staff Engineer to Senior Staff Engineer Promotion
**Skill Genus:** 3.3-DOTNET-WEB
**Author:** Abhishek Singh
**Companion To:** Requirement-HLD.md

---

## Table of Contents

1. [Assignment Deliverables Map](#1-assignment-deliverables-map)
2. [Q1 — Solution Approach Document Guidance](#2-q1--solution-approach-document-guidance)
3. [Q2 — Estimation Guidance](#3-q2--estimation-guidance)
4. [Q3 — DAR: Document Management and Workflow](#4-q3--dar-document-management-and-workflow)
5. [Q4 — POC: Project Structure and Key Flows](#5-q4--poc-project-structure-and-key-flows)
6. [Detailed Service Specifications](#6-detailed-service-specifications)
7. [Database Schema Design](#7-database-schema-design)
8. [API Contract Definitions](#8-api-contract-definitions)
9. [Sequence Diagrams — Key Flows](#9-sequence-diagrams--key-flows)
10. [Component Interaction Map](#10-component-interaction-map)
11. [Claims Lifecycle State Machine](#11-claims-lifecycle-state-machine)
12. [Assumptions Log](#12-assumptions-log)

---

## 1. Assignment Deliverables Map

### 1.1 What, Why, How, When, Who

| Dimension | Detail |
|---|---|
| **WHAT** | Design and deliver a modern eClaims insurance platform for "YCompany" — a fictional US-based auto insurer with 200M+ customers. The existing claims process is entirely manual (paper, cheques, in-person adjusters). You must design a digital replacement. |
| **WHY** | This is your promotion assignment from Staff Engineer to Senior Staff Engineer. It tests your ability to architect a full system — not just code it. The evaluators want to see that you can think like an architect: trade-offs, NFRs, estimation, and technology decisions. |
| **HOW** | Four structured deliverables: (1) Solution Approach Document (HLD), (2) Project Estimation, (3) Decision Analysis and Resolution (DAR), (4) A minimal working POC. |
| **WHEN** | Submit, then expect panel discussion within 4-6 weeks. Promotion is effective from the 1st of the month the process completes. |
| **WHO (evaluators)** | A panel of Senior Staff Engineers and above. They will judge architecture depth, clarity of documentation, estimation realism, and POC code quality/structure. |

### 1.2 The Four Deliverables at a Glance

| # | Deliverable | Template | Primary Skill Demonstrated |
|---|---|---|---|
| Q1 | Solution Approach Document | COE-A&S-RFP Solution Approach Template v1.0 | Architecture, Technical Solutioning |
| Q2 | Estimation Sheet | COE-Estimates-Template.xltm | Effort Estimation, Planning |
| Q3 | DAR (Decision Analysis and Resolution) | DAR Template.docx | Technical decision-making, Trade-off analysis |
| Q4 | Working POC (.NET) | None (your own project) | Coding, Design Patterns, Project Structure |

### 1.3 Competency Gaps Being Assessed

Based on the Genus for 3.3-DOTNET-WEB, the assignment specifically probes the competencies marked "Not Started" in your genus report:

| Gap | Where It Is Tested |
|---|---|
| Architecture (Capable) | Q1 — Solution Approach Document |
| Pre-sales support | Q1 — Assumptions, Scope, and Estimation realism |
| REST (full understanding) | Q1 — API design in tech stack; Q4 — POC APIs |
| Azure DevOps suite | Q1 — CI/CD pipeline design; Q2 — delivery phases |
| Terraform / ARM | Q1 — IaC section; Q3 — deployment tooling option |

---

## 2. Q1 — Solution Approach Document Guidance

### 2.1 What the Template Expects (Section by Section)

The Solution Approach Document maps to the COE-A&S-RFP template. Here is what goes in each section with specific content hints for eClaims:

#### Section: Preface / Introduction
- State that this is for YCompany's eClaims modernization initiative.
- Scope: auto insurance claims only (term/life out of scope per the case study).
- Technology: .NET 8 + Azure + React (your chosen stack).

#### Section: Strategy Overview / Solution Architecture
This is the core of Q1. Must cover:

| Sub-topic | Minimum Content |
|---|---|
| Multi-layer architecture diagram | Presentation -> Gateway -> Microservices -> Data -> Infra |
| Bounded contexts | Policy, Claims, Adjudication, Payment, Document, Identity, Notification |
| Communication patterns | REST (sync) for queries, Service Bus (async) for events |
| Technology stack table | Every tier: frontend, backend, DB, messaging, cache, infra |
| NFR summary page | Table with each NFR, target metric, and architectural response |
| Assumptions and scope | In-scope vs out-of-scope items; list 10-15 assumptions |
| Performance and scalability | HPA on AKS, Redis caching strategy, DB read replicas |
| Deployment strategy | AKS + Docker + Azure DevOps CI/CD pipeline |

#### Section: NFR Page (Pull out as a standalone)
The assignment explicitly says *"Pull out NFR into a single page as appropriate."* Create a dedicated 1-page NFR summary:

| NFR | Requirement | Solution Response |
|---|---|---|
| Availability | 24x7 uptime, self-healing | AKS pod restarts, multi-zone deployment |
| Response Time | 99% of requests < 5000ms | Target P95 < 500ms; far exceeds requirement |
| Scalability | Handle increased future load | Microservices + HPA + Azure Service Bus |
| Security | OWASP Top 10 | WAF + JWT + RBAC + encryption at rest |
| Observability | Monitor and maintain | Application Insights + Serilog + OTel |
| Configurability | No code changes for role changes | RBAC via Azure AD / policy config |
| Testability | Must be testable | Unit + Integration + Contract tests in pipeline |

#### Section: Diagrams Required (Visio source files)
Per the MSAG guidelines, provide the following diagrams:

| Diagram | Type | MSAG Reference |
|---|---|---|
| As-Is vs To-Be | Solution Diagram — Transition | Section 1.1 |
| System Context | System Model — Functional Aspect | Section 2.2 |
| Logical Architecture | Application Architecture — Basic | Section 3.2 |
| Deployment Architecture | System Model — Technical Aspect | Section 2.3 |
| Data Flow (Claim Submission) | Solution Diagram — Data Flow | Section 1.3 |
| CI/CD Pipeline | Process Diagram | Section 1.4 |

#### Section: Assumptions and Scope

**In Scope:**
- Auto insurance claims only
- Customer portal (web + mobile-ready responsive web)
- Partner workshop portal
- Internal portal (Adjuster, Surveyor, Case Manager, Auditor)
- Reporting and analytics for management
- Document management and archival
- Alerts and notifications (email + SMS)

**Out of Scope:**
- Term insurance and life insurance claims
- Native mobile app (assumed responsive web covers mobile initially)
- Mainframe/legacy policy system migration
- Claims for vehicles outside the US
- Multi-lingual support (English only per NFR)
- Chatbot or AI-assisted claims intake

**Key Assumptions (must write at least 10):**
1. YCompany already has a policy management system; eClaims integrates with it via API.
2. Partner workshops will be onboarded with training; portal must be simple and intuitive.
3. Car rental partner integration is via API; no manual steps needed from the customer portal.
4. The surveyor and adjuster may be in the field; mobile-responsive UI is mandatory.
5. SMS notifications will use a third-party SMS gateway (Twilio / Azure Communication Services).
6. All payments to customers and workshops are electronic; cheques are eliminated.
7. Fraud detection is rule-based initially; ML model is a future enhancement.
8. Document management system must retain documents for 7 years for compliance.
9. Identity management leverages an existing enterprise IdP (Azure AD B2C assumed).
10. The system is deployed on Azure; on-premise deployment is a future option.
11. Reporting uses SSRS or Power BI Embedded; ad-hoc reporting is not required initially.
12. The system handles up to 10,000 concurrent users at peak.

---

## 3. Q2 — Estimation Guidance

### 3.1 Estimation Template Structure

The COE Estimation Template supports exactly 6 phases. Map the assignment's required phases as follows:

| Phase | Template Phase Name | Key Activities |
|---|---|---|
| 1 | Requirement Specifications and System Design | Requirements workshop, use case elaboration, HLD, LLD, architecture review |
| 2 | Implementation | Backend services (8 microservices), Frontend (3 portals), Integration, DB |
| 3 | Testing | Unit, Integration, System, Performance, Security (SAST/DAST) |
| 4 | UAT | Business UAT with YCompany, bug fixing, sign-off |
| 5 | Documentation, Go-Live, Transition | Deployment runbook, user manuals, production deployment, hypercare |
| 6 | Project Management and Coordination | PM effort across all phases, status reporting, risk management |

### 3.2 Estimation Breakdown by Component

Use the template's "Unit" column to estimate by module/screen count. Here is a suggested breakdown:

#### Phase 1: Requirements and Design (suggested: ~120 PDs)

| Activity | Unit | Count | PDs |
|---|---|---|---|
| Requirements Workshop | Sessions | 10 | 15 |
| Use Case Documentation | Use Cases | 30 | 30 |
| High Level Design (Solution Approach Doc) | Document | 1 | 25 |
| Low Level Design (DB schema, APIs, sequences) | Document | 1 | 20 |
| Architecture Review + Sign-off | Reviews | 3 | 10 |
| Environment Setup (Dev + QA) | Environments | 2 | 20 |

#### Phase 2: Implementation (suggested: ~450-500 PDs)

| Component | Unit | Count | Complexity |
|---|---|---|---|
| Identity Service (Auth, RBAC) | Service | 1 | High |
| Claims Service (FNOL, lifecycle) | Service | 1 | High |
| Document Service (Upload, OCR, Archive) | Service | 1 | Medium |
| Adjudication Service (Rules engine) | Service | 1 | High |
| Notification Service (Email/SMS) | Service | 1 | Low |
| Payment Service (Initiate, track) | Service | 1 | Medium |
| Fraud Detection (Rule-based scoring) | Service | 1 | Medium |
| Reporting Service (Dashboards) | Service | 1 | Medium |
| Customer Portal (Web, React) | Screens | 15 | Medium |
| Partner Workshop Portal | Screens | 10 | Medium |
| Internal Portal (Adjuster/Case Mgr) | Screens | 12 | Medium |
| CI/CD Pipeline (Azure DevOps) | Pipelines | 8 | Low |
| Infrastructure (Terraform/AKS) | Environments | 3 | Medium |

#### Phase 3: Testing (suggested: ~200 PDs)

| Activity | Unit | Count |
|---|---|---|
| Unit Test Cases | Test Cases | ~500 |
| Integration Test Cases | Test Cases | ~100 |
| System Test Cases | Test Cases | ~150 |
| Performance Test (JMeter/k6) | Scenarios | 20 |
| Security Testing (OWASP ZAP + manual) | Reports | 2 |
| Bug Fix buffer | % of dev effort | 15% |

#### Phase 4: UAT (~60 PDs)
- 2 UAT cycles, 2 weeks each
- Dedicated UAT support from dev team

#### Phase 5: Documentation and Go-Live (~40 PDs)
- User manual (customer, adjuster, admin)
- Deployment runbook
- Production cutover + hypercare (2 weeks)

#### Phase 6: Project Management (~80 PDs)
- ~15% of total development effort (standard PM overhead)

#### Summary Roll-up

| Phase | Effort (PDs) |
|---|---|
| Phase 1 | 120 |
| Phase 2 | 480 |
| Phase 3 | 200 |
| Phase 4 | 60 |
| Phase 5 | 40 |
| Phase 6 | 80 |
| **Total** | **980 PDs** |

### 3.3 Resource Plan (Indicative)

| Role | Count | Duration |
|---|---|---|
| Solution Architect | 1 | Full project |
| .NET Backend Developers | 4 | Phases 1-3 |
| Frontend (React) Developers | 2 | Phases 2-3 |
| QA Engineers | 2 | Phases 2-4 |
| DevOps Engineer | 1 | Phases 1-5 |
| Business Analyst | 1 | Phase 1 + UAT |
| Project Manager | 1 | Full project |
| **Total** | **12** | |

### 3.4 Schedule (Indicative — ~14 months)

```
Month 1-2   : Phase 1 - Requirements and Design
Month 3-9   : Phase 2 - Implementation (parallel frontend/backend streams)
Month 8-11  : Phase 3 - Testing (overlaps with Phase 2 tail)
Month 11-12 : Phase 4 - UAT
Month 12-13 : Phase 5 - Go-Live
Ongoing     : Phase 6 - PM throughout
```

---

## 4. Q3 — DAR: Document Management and Workflow

### 4.1 Objective

The DAR must compare tools/technologies for two purposes:
1. **Document Management System (DMS)** — storing, archiving, and retrieving claim documents
2. **Workflow Engine** — orchestrating the claims lifecycle (submit -> review -> adjudicate -> pay)

These two may be addressed in one DAR or split into two. Recommend one DAR with two sections.

### 4.2 Document Management System — Tools to Compare

| Tool | Type | Why Include |
|---|---|---|
| Azure Blob Storage + Azure Cognitive Search | Cloud-native | Microsoft ecosystem, cost-effective, scalable, native .NET SDK |
| SharePoint Online / OneDrive for Business | Enterprise DMS | Common in insurance; Nagarro has expertise |
| OpenText Content Suite | Enterprise DMS | Industry-leading for insurance/compliance-heavy sectors |
| Laserfiche | Mid-market DMS | Strong compliance and retention features |

**Recommended winner:** Azure Blob Storage + Azure Cognitive Search + Azure Purview (governance)

**Justification for recommendation:**
- Native integration with the Azure stack chosen for the platform
- Cost-effective at scale (pay-per-GB storage, pay-per-query search)
- Azure Purview handles data governance and retention policies
- OCR/AI Document Intelligence available natively
- No additional license cost (vs. SharePoint/OpenText which add significant per-user cost)

### 4.3 Workflow Engine — Tools to Compare

| Tool | Type | Why Include |
|---|---|---|
| Azure Durable Functions | Serverless workflow | Azure-native, code-first, easy integration |
| Windows Workflow Foundation (WF) | .NET built-in | Familiar to .NET devs, mature |
| Camunda BPM | Open-source BPMN engine | Industry standard, BPMN 2.0 visual modeling |
| Azure Logic Apps | Low-code workflow | Cloud-native, good for integration workflows |
| NRules (custom rule engine) | Code-based rules | Lightweight, embeddable, .NET native |

**Recommended winner:** Azure Durable Functions (for orchestration) + NRules (for adjudication rules)

**Justification:**
- Durable Functions natively handles long-running, stateful workflows (claims can take days)
- Built-in retry, timeout, and compensation support (saga-compatible)
- NRules for the adjudication step keeps business rules externalizable without a heavyweight BPMN tool
- Eliminates the need for a separate BPM server/license

### 4.4 DAR Comparison Matrix Structure

Use the DAR template's point matrix. Suggested evaluation attributes:

| Attribute | Weighting (%) |
|---|---|
| Feature completeness | 25 |
| Integration with .NET/Azure | 20 |
| Licensing cost | 15 |
| Operational complexity | 15 |
| Compliance/audit support | 15 |
| Community/vendor support | 10 |
| **Total** | **100** |

Score each tool 1-5 per attribute, multiply by weight, sum to get final score.

### 4.5 DAR Document Sections Checklist

| Section | Content Required |
|---|---|
| 1. Introduction | What decision is being made; why it matters for eClaims |
| 2. Requirements at a Glance | Pull the relevant NFR and functional requirements from the case study |
| 3. Available Tools | 3-4 tools per decision; features + pricing for each |
| 4. Comparison Analysis | Point matrix; comparison tables (one row per tool, one col per attribute) |
| 5. Recommendation | Clearly state winner; justify with the matrix score |
| 6. Assumptions | E.g., "Assumed Azure is the cloud platform"; "Assumed claims docs average 5MB" |
| 7. Risks | E.g., "Azure Blob Search does not support full BPMN visual modeling if needed later" |
| 8. Appendix / References | Microsoft docs, Gartner reports, vendor pricing pages |

---

## 5. Q4 — POC: Project Structure and Key Flows

### 5.1 Technology Choice

Use **.NET 8 + ASP.NET Core Web API** (backend) and **React** or a simple **Razor Pages / MVC** frontend.

The panel cares more about structure and design than a full working system. Pick one of these scopes:
- Option A (broader, simpler): MVC monolith with layered architecture — shows all tiers clearly
- Option B (more impressive): 2 microservices + API Gateway stub — shows microservices thinking

Recommendation: **Option A** for clarity within the time constraint. Mention in code comments where microservice boundaries would be drawn in production.

### 5.2 Recommended Project Folder Structure

```
eClaims.sln
|
+-- src/
|   |
|   +-- eClaims.Web/                          # ASP.NET Core MVC or Razor Pages
|   |   +-- Controllers/
|   |   |   +-- ClaimsController.cs
|   |   |   +-- CustomerController.cs
|   |   |   +-- AdjudicationController.cs
|   |   |   +-- DocumentController.cs
|   |   |   +-- AccountController.cs
|   |   +-- Views/                            # Razor views (or wwwroot for React SPA)
|   |   +-- Models/                           # ViewModels (presentation layer only)
|   |   +-- Filters/                          # AuthFilter, ExceptionFilter
|   |   +-- Program.cs
|   |   +-- appsettings.json
|   |
|   +-- eClaims.Application/                  # Business / Application layer
|   |   +-- Interfaces/
|   |   |   +-- IClaimsService.cs
|   |   |   +-- IDocumentService.cs
|   |   |   +-- INotificationService.cs
|   |   |   +-- IAdjudicationService.cs
|   |   +-- Services/
|   |   |   +-- ClaimsService.cs
|   |   |   +-- DocumentService.cs
|   |   |   +-- NotificationService.cs
|   |   |   +-- AdjudicationService.cs
|   |   +-- DTOs/
|   |   |   +-- ClaimDto.cs
|   |   |   +-- SubmitClaimRequest.cs
|   |   |   +-- AdjudicationDecisionDto.cs
|   |   +-- Mappings/
|   |   |   +-- ClaimProfile.cs               # AutoMapper profiles
|   |   +-- Validators/
|   |       +-- SubmitClaimRequestValidator.cs # FluentValidation
|   |
|   +-- eClaims.Domain/                       # Domain models (pure, no dependencies)
|   |   +-- Entities/
|   |   |   +-- Claim.cs
|   |   |   +-- ClaimDocument.cs
|   |   |   +-- AdjudicationDecision.cs
|   |   |   +-- Policy.cs
|   |   |   +-- User.cs
|   |   |   +-- Workshop.cs
|   |   +-- Enums/
|   |   |   +-- ClaimStatus.cs
|   |   |   +-- ClaimType.cs
|   |   |   +-- NotificationType.cs
|   |   +-- Events/
|   |   |   +-- ClaimSubmittedEvent.cs
|   |   |   +-- ClaimAdjudicatedEvent.cs
|   |   +-- Exceptions/
|   |       +-- ClaimNotFoundException.cs
|   |       +-- PolicyNotCoveredException.cs
|   |
|   +-- eClaims.Infrastructure/               # Data access, external services
|   |   +-- Persistence/
|   |   |   +-- EClaimsDbContext.cs
|   |   |   +-- Configurations/
|   |   |   |   +-- ClaimConfiguration.cs     # EF Core Fluent API
|   |   |   +-- Migrations/
|   |   |   +-- Repositories/
|   |   |       +-- ClaimsRepository.cs
|   |   |       +-- DocumentRepository.cs
|   |   +-- ExternalServices/
|   |   |   +-- BlobStorageService.cs
|   |   |   +-- EmailNotificationService.cs
|   |   |   +-- SmsNotificationService.cs
|   |   +-- DependencyInjection.cs            # IServiceCollection extension
|   |
|   +-- eClaims.Api/                          # (Optional) Thin Web API layer (if not using MVC)
|       +-- Controllers/
|       +-- Middleware/
|       |   +-- ExceptionHandlingMiddleware.cs
|       +-- Program.cs
|
+-- tests/
|   +-- eClaims.UnitTests/
|   |   +-- Services/
|   |   |   +-- ClaimsServiceTests.cs
|   |   |   +-- AdjudicationServiceTests.cs
|   |   +-- Validators/
|   |       +-- SubmitClaimRequestValidatorTests.cs
|   |
|   +-- eClaims.IntegrationTests/
|       +-- ClaimsApiIntegrationTests.cs
|
+-- docker-compose.yml                        # Local dev: API + SQL Server
+-- README.md                                 # Build instructions
+-- eClaims.sln
```

### 5.3 Key Features to Demonstrate in POC

Focus on these flows; they showcase the most architecture thinking:

| Feature | What to Show | Why Panel Cares |
|---|---|---|
| Claim Submission (FNOL) | Controller -> Service -> Repository -> DB (with validation) | Layered architecture, input validation |
| Document Upload | Multipart form -> Service -> BlobStorage (stubbed) | Separation of concerns, external service abstraction |
| Claim Status Tracking | GET endpoint with claim ID; returns status and history | REST design, proper HTTP status codes |
| Role-Based Access | `[Authorize(Roles = "Adjuster")]` on adjudication endpoints | Security at application layer |
| Adjudication Decision | Service reads rules, sets claim status, fires event | Business logic in service layer (not controller) |
| Event/Notification | After adjudication, notification service is called | Loose coupling via interfaces, testability |

### 5.4 Code Quality Checklist for POC

- [ ] Dependency injection used throughout (no `new` for services)
- [ ] Business logic lives in Application layer, NOT controllers
- [ ] Domain entities have no EF Core or infrastructure references
- [ ] All external dependencies injected via interfaces
- [ ] At least 10 meaningful unit tests for business logic
- [ ] No hardcoded connection strings (use `appsettings.json` + `IConfiguration`)
- [ ] Proper HTTP status codes (201 Created, 404 Not Found, 422 Unprocessable)
- [ ] Input validation on all POST/PUT requests
- [ ] Swagger/OpenAPI configured on the API
- [ ] README explains how to build, run, and test
- [ ] Solution compiles clean with `dotnet build`
- [ ] `docker-compose.yml` starts the app + database

### 5.5 What NOT to Build in POC (save time)
- Full authentication flow (stub with a simple JWT middleware or comment where it goes)
- All 3 portals (build Customer Portal only; comment that others follow same pattern)
- Reporting module (mention in README it would use SSRS / Power BI Embedded)
- Real blob storage (use a local stub implementing `IDocumentStorageService`)
- All 30+ API endpoints (implement 6-8 key endpoints, structure implies the rest)

---

## 6. Detailed Service Specifications

### 6.1 Claims Service

**Responsibility:** Core claim lifecycle management from FNOL to settlement.

**State Machine:**
```
DRAFT --> SUBMITTED --> UNDER_REVIEW --> PENDING_DOCUMENTS
                                              |
                             +----------------+
                             |
                        UNDER_REVIEW --> ADJUDICATED --> SETTLED
                                     \
                                      --> REJECTED
                                      --> FRAUD_SUSPECTED
```

**Transition Rules:**

| From | To | Trigger | Actor |
|---|---|---|---|
| DRAFT | SUBMITTED | Customer submits FNOL form | Customer |
| SUBMITTED | UNDER_REVIEW | Case Manager assigns Surveyor | System (auto) |
| UNDER_REVIEW | PENDING_DOCUMENTS | Adjuster requests more docs | Adjuster |
| PENDING_DOCUMENTS | UNDER_REVIEW | Customer uploads requested docs | Customer |
| UNDER_REVIEW | ADJUDICATED | Adjuster completes adjudication | Adjuster |
| ADJUDICATED | SETTLED | Payment successfully disbursed | Payment Service |
| ADJUDICATED | REJECTED | Adjuster rejects with reason | Adjuster |
| Any | FRAUD_SUSPECTED | Fraud score > 80 | Fraud Service |

**Key Domain Events Published:**
- `ClaimSubmittedEvent` (triggers: assignment to case manager, notification to customer)
- `ClaimAdjudicatedEvent` (triggers: payment initiation, customer notification)
- `ClaimSettledEvent` (triggers: workshop payment, final customer notification)

### 6.2 Adjudication Service

**Responsibility:** Evaluate a claim against policy coverage and determine the settlement amount.

**Adjudication Logic (simplified rule set):**

| Rule | Condition | Action |
|---|---|---|
| Coverage Check | Claim type not covered by policy | Reject with reason |
| Deductible Application | Claim amount > deductible | Approve (amount - deductible) |
| Policy Limit Check | Claim amount > policy limit | Approve up to policy limit |
| Fraud Gate | Fraud score > 80 | Flag for manual review |
| Auto-Approval | Claim amount < $500 AND fraud score < 20 | Auto-approve |

**NRules Implementation Sketch:**
```csharp
// Domain rule expressed declaratively
public class LowValueAutoApprovalRule : Rule
{
    public override void Define()
    {
        ClaimAdjudicationContext context = null;
        When()
            .Match<ClaimAdjudicationContext>(() => context,
                c => c.ClaimAmount < 500 && c.FraudScore < 20);
        Then()
            .Do(_ => context.ApproveWithAmount(context.ClaimAmount));
    }
}
```

### 6.3 Document Service

**Responsibility:** Secure storage and retrieval of all claim-related documents.

**Document Types Supported:**

| Type | Accepted Formats | Max Size | Retention |
|---|---|---|---|
| Police Report | PDF, JPG, PNG | 10 MB | 7 years |
| Accident Photos | JPG, PNG, HEIC | 5 MB each | 7 years |
| Repair Estimate | PDF | 10 MB | 7 years |
| Work Order | PDF | 10 MB | 7 years |
| ID Proof | PDF, JPG | 5 MB | 7 years |
| Payment Receipt | PDF | 5 MB | 7 years |

**Security Controls on Document Upload:**
1. File extension whitelist validation
2. MIME type sniffing (don't trust extension alone)
3. Virus scan via Azure Defender for Storage (async)
4. SAS URL generation with 1-hour expiry for download
5. All documents tagged with ClaimId, UploadedByUserId, UploadTimestamp

### 6.4 Notification Service

**Trigger Events and Templates:**

| Event | Recipients | Channel | Template Key |
|---|---|---|---|
| Claim Submitted | Customer | Email + SMS | claim_submitted |
| Surveyor Assigned | Customer | Email | surveyor_assigned |
| Documents Requested | Customer | Email + SMS | docs_requested |
| Claim Adjudicated (Approved) | Customer, Workshop | Email + SMS | claim_approved |
| Claim Adjudicated (Rejected) | Customer | Email | claim_rejected |
| Payment Initiated | Customer | Email + SMS | payment_initiated |
| Payment Completed | Customer, Workshop | Email + SMS | payment_completed |
| Vehicle Ready | Customer | Email + SMS | vehicle_ready |

---

## 7. Database Schema Design

### 7.1 Claims Service Database

```sql
-- Core claims table
CREATE TABLE Claims (
    ClaimId         UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    PolicyId        UNIQUEIDENTIFIER    NOT NULL,       -- FK to Policy Service (cross-service ref)
    CustomerId      UNIQUEIDENTIFIER    NOT NULL,       -- FK to Identity Service
    ClaimType       NVARCHAR(50)        NOT NULL,       -- 'AUTO_DAMAGE', 'THEFT', 'TOTAL_LOSS'
    Status          NVARCHAR(50)        NOT NULL,       -- ClaimStatus enum
    IncidentDate    DATETIME2           NOT NULL,
    IncidentDesc    NVARCHAR(2000)      NOT NULL,
    ClaimedAmount   DECIMAL(18,2)       NULL,
    ApprovedAmount  DECIMAL(18,2)       NULL,
    SubmittedAt     DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),
    UpdatedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),
    RowVersion      ROWVERSION,                         -- Optimistic concurrency
    CONSTRAINT PK_Claims PRIMARY KEY (ClaimId)
);

CREATE INDEX IX_Claims_CustomerId ON Claims(CustomerId);
CREATE INDEX IX_Claims_Status ON Claims(Status);
CREATE INDEX IX_Claims_SubmittedAt ON Claims(SubmittedAt DESC);

-- Immutable audit trail for every status change
CREATE TABLE ClaimStatusHistory (
    HistoryId       BIGINT              NOT NULL IDENTITY(1,1),
    ClaimId         UNIQUEIDENTIFIER    NOT NULL,
    FromStatus      NVARCHAR(50)        NULL,
    ToStatus        NVARCHAR(50)        NOT NULL,
    ChangedByUserId UNIQUEIDENTIFIER    NOT NULL,
    ChangedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),
    Notes           NVARCHAR(500)       NULL,
    CONSTRAINT PK_ClaimStatusHistory PRIMARY KEY (HistoryId),
    CONSTRAINT FK_ClaimStatusHistory_Claims FOREIGN KEY (ClaimId) REFERENCES Claims(ClaimId)
);

-- Assignment of case manager, surveyor, adjuster per claim
CREATE TABLE ClaimAssignments (
    AssignmentId    UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    ClaimId         UNIQUEIDENTIFIER    NOT NULL,
    Role            NVARCHAR(50)        NOT NULL,       -- 'SURVEYOR', 'ADJUSTER', 'CASE_MANAGER'
    UserId          UNIQUEIDENTIFIER    NOT NULL,
    AssignedAt      DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),
    IsActive        BIT                 NOT NULL DEFAULT 1,
    CONSTRAINT PK_ClaimAssignments PRIMARY KEY (AssignmentId),
    CONSTRAINT FK_ClaimAssignments_Claims FOREIGN KEY (ClaimId) REFERENCES Claims(ClaimId)
);

-- Workshop assignment for repair
CREATE TABLE ClaimWorkshops (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    ClaimId         UNIQUEIDENTIFIER    NOT NULL,
    WorkshopId      UNIQUEIDENTIFIER    NOT NULL,       -- cross-service ref
    AppointmentDate DATETIME2           NULL,
    Status          NVARCHAR(50)        NOT NULL,       -- 'BOOKED', 'IN_REPAIR', 'COMPLETED'
    CONSTRAINT PK_ClaimWorkshops PRIMARY KEY (Id),
    CONSTRAINT FK_ClaimWorkshops_Claims FOREIGN KEY (ClaimId) REFERENCES Claims(ClaimId)
);
```

### 7.2 Adjudication Service Database

```sql
CREATE TABLE AdjudicationDecisions (
    DecisionId      UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    ClaimId         UNIQUEIDENTIFIER    NOT NULL,
    AdjudicatorId   UNIQUEIDENTIFIER    NOT NULL,
    Decision        NVARCHAR(50)        NOT NULL,       -- 'APPROVED', 'REJECTED', 'PARTIAL'
    ApprovedAmount  DECIMAL(18,2)       NULL,
    RejectReason    NVARCHAR(1000)      NULL,           -- Required if REJECTED
    PolicyClause    NVARCHAR(500)       NULL,           -- Clause cited for rejection (IRDAI requirement)
    FraudScore      INT                 NOT NULL,
    DecidedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),
    OverriddenBy    UNIQUEIDENTIFIER    NULL,           -- Case Manager override
    OverrideReason  NVARCHAR(500)       NULL,
    CONSTRAINT PK_AdjudicationDecisions PRIMARY KEY (DecisionId)
);
```

### 7.3 Document Service Database (Metadata only; binary in Blob Storage)

```sql
CREATE TABLE ClaimDocuments (
    DocumentId      UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    ClaimId         UNIQUEIDENTIFIER    NOT NULL,
    DocumentType    NVARCHAR(100)       NOT NULL,
    OriginalFileName NVARCHAR(500)      NOT NULL,
    BlobPath        NVARCHAR(2000)      NOT NULL,       -- Azure Blob URI (not public URL)
    ContentType     NVARCHAR(100)       NOT NULL,
    SizeBytes       BIGINT              NOT NULL,
    UploadedByUserId UNIQUEIDENTIFIER   NOT NULL,
    UploadedAt      DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),
    IsDeleted       BIT                 NOT NULL DEFAULT 0,
    DeletedAt       DATETIME2           NULL,
    RetentionExpiry DATETIME2           NOT NULL,       -- UploadedAt + 7 years
    CONSTRAINT PK_ClaimDocuments PRIMARY KEY (DocumentId)
);
```

### 7.4 Identity Service Database

```sql
CREATE TABLE Users (
    UserId          UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    Email           NVARCHAR(320)       NOT NULL,
    PasswordHash    NVARCHAR(512)       NULL,           -- NULL if external IdP user
    ExternalIdpSub  NVARCHAR(256)       NULL,           -- Azure AD B2C subject
    IsActive        BIT                 NOT NULL DEFAULT 1,
    CreatedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT PK_Users PRIMARY KEY (UserId),
    CONSTRAINT UQ_Users_Email UNIQUE (Email)
);

CREATE TABLE UserRoles (
    UserId  UNIQUEIDENTIFIER NOT NULL,
    Role    NVARCHAR(100)    NOT NULL,
    CONSTRAINT PK_UserRoles PRIMARY KEY (UserId, Role),
    CONSTRAINT FK_UserRoles_Users FOREIGN KEY (UserId) REFERENCES Users(UserId)
);

-- Consent capture (DPDP Act 2023)
CREATE TABLE UserConsents (
    ConsentId       UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    UserId          UNIQUEIDENTIFIER    NOT NULL,
    ConsentType     NVARCHAR(100)       NOT NULL,       -- 'DATA_PROCESSING', 'MARKETING', etc.
    ConsentGiven    BIT                 NOT NULL,
    ConsentTimestamp DATETIME2          NOT NULL DEFAULT SYSUTCDATETIME(),
    IpAddress       VARBINARY(16)       NULL,           -- Stored encrypted
    CONSTRAINT PK_UserConsents PRIMARY KEY (ConsentId)
);
```

---

## 8. API Contract Definitions

### 8.1 Claims API — Key Endpoints

| Method | Endpoint | Auth | Request | Response |
|---|---|---|---|---|
| POST | `/api/v1/claims` | Customer | `SubmitClaimRequest` | `201 ClaimDto` |
| GET | `/api/v1/claims/{claimId}` | Customer, Adjuster | - | `200 ClaimDto` |
| GET | `/api/v1/claims` | Customer | `?status=&page=&size=` | `200 PagedResult<ClaimDto>` |
| PUT | `/api/v1/claims/{claimId}/status` | Adjuster, CaseMgr | `UpdateStatusRequest` | `200 ClaimDto` |
| POST | `/api/v1/claims/{claimId}/documents` | Customer | Multipart form | `201 DocumentDto` |
| GET | `/api/v1/claims/{claimId}/history` | All roles | - | `200 List<StatusHistoryDto>` |
| POST | `/api/v1/claims/{claimId}/adjudicate` | Adjuster | `AdjudicateClaimRequest` | `200 DecisionDto` |
| GET | `/api/v1/claims/reports/processing-time` | Manager+ | `?region=&from=&to=` | `200 ReportDto` |

### 8.2 SubmitClaimRequest DTO

```csharp
public record SubmitClaimRequest
{
    [Required]
    public Guid PolicyId { get; init; }

    [Required]
    [EnumDataType(typeof(ClaimType))]
    public string ClaimType { get; init; }

    [Required]
    public DateTime IncidentDate { get; init; }

    [Required]
    [MaxLength(2000)]
    public string IncidentDescription { get; init; }

    public decimal? EstimatedClaimAmount { get; init; }

    public string? PoliceReportNumber { get; init; }

    [Required]
    public GeoLocation IncidentLocation { get; init; }
}

public record GeoLocation(double Latitude, double Longitude, string? ZipCode);
```

### 8.3 ClaimDto (Response)

```csharp
public record ClaimDto
{
    public Guid ClaimId { get; init; }
    public string ClaimNumber { get; init; }       // Human-readable: ECL-2026-XXXXX
    public string Status { get; init; }
    public string ClaimType { get; init; }
    public DateTime IncidentDate { get; init; }
    public decimal? ClaimedAmount { get; init; }
    public decimal? ApprovedAmount { get; init; }
    public DateTime SubmittedAt { get; init; }
    public string? AssignedAdjusterName { get; init; }
    public string? AssignedWorkshopName { get; init; }
    public List<StatusHistoryEntryDto> RecentHistory { get; init; }
}
```

### 8.4 HTTP Status Code Conventions

| Scenario | Code | Notes |
|---|---|---|
| Resource created | 201 Created | Include `Location` header |
| Successful read/update | 200 OK | |
| Request accepted (async) | 202 Accepted | Fraud scoring, payment initiation |
| Invalid input | 422 Unprocessable Entity | FluentValidation errors in body |
| Not found | 404 Not Found | Claim/policy not found |
| Unauthorized | 401 Unauthorized | Missing or invalid JWT |
| Forbidden | 403 Forbidden | Valid JWT but wrong role |
| Conflict | 409 Conflict | Claim already in terminal state |
| Server error | 500 Internal Server Error | Generic; details in logs only |

---

## 9. Sequence Diagrams — Key Flows

### 9.1 Claim Submission (FNOL)

```
Customer     CustomerPortal    ClaimsAPI    ClaimsService    PolicyAPI    DB       ServiceBus
   |               |               |               |              |         |           |
   |--[fill form]->|               |               |              |         |           |
   |               |--POST /claims>|               |              |         |           |
   |               |               |--validate JWT>|              |         |           |
   |               |               |               |--GET /policy>|         |           |
   |               |               |               |<--policy OK--|         |           |
   |               |               |               |--INSERT Claim---------->|          |
   |               |               |               |<--ClaimId--------------|           |
   |               |               |               |--Publish ClaimSubmitted----------->|
   |               |               |<--201 ClaimDto|              |         |           |
   |               |<--claimNumber--|               |              |         |           |
   |<--confirmation|               |               |              |         |           |

(Async: NotificationService subscribes to ClaimSubmitted -> sends email/SMS to Customer)
(Async: CaseAssignmentService subscribes -> assigns Surveyor/Adjuster/CaseManager)
```

### 9.2 Adjudication Flow

```
Adjuster    InternalPortal   AdjudicationAPI   FraudService   ClaimsAPI    DB
   |              |                |                 |              |         |
   |--[open claim]>|               |                 |              |         |
   |              |--GET /claims/xx>                 |              |         |
   |              |<--ClaimDto-----|                 |              |         |
   |--[adjudicate]>|               |                 |              |         |
   |              |--POST /adjudicate>               |              |         |
   |              |                |--GET fraud score>             |         |
   |              |                |<--score: 15------|             |         |
   |              |                |--apply rules (NRules)         |         |
   |              |                |--PUT /claims/xx/status------->|         |
   |              |                |<--200 OK-----------------------|         |
   |              |                |--INSERT Decision------------------------------>|
   |              |<--200 DecisionDto|               |              |         |
   |<--result shown|               |                 |              |         |

(Async: ClaimAdjudicatedEvent -> PaymentService -> NotificationService)
```

### 9.3 Document Upload

```
Customer     CustomerPortal    DocumentAPI    DocumentService    VirusScan    BlobStorage   DB
   |               |               |               |                 |             |          |
   |--[upload file]>|              |               |                 |             |          |
   |               |--POST multipart>              |                 |             |          |
   |               |               |--validate ext/MIME             |             |          |
   |               |               |               |--async scan---->|             |          |
   |               |               |               |--upload stream---------------->|          |
   |               |               |               |<--blobUri-----------------------|          |
   |               |               |               |--INSERT metadata (blobUri)----->|          |
   |               |               |<--201 DocumentId              |             |          |
   |               |<--success-----|               |                 |             |          |

(If virus found: blob deleted, document marked QUARANTINED, alert sent to admin)
```

---

## 10. Component Interaction Map

```
                    +-------------------+
                    |   React/Web UI    |
                    |  (Customer Portal |
                    |  Partner Portal   |
                    |  Internal Portal) |
                    +--------+----------+
                             |  HTTPS
                    +--------v----------+
                    |  Azure Front Door |
                    |  + WAF            |
                    +--------+----------+
                             |
                    +--------v----------+
                    |  NGINX Ingress    |
                    |  (API Gateway)    |
                    +--------+----------+
                             |
         +-------------------+--------------------+
         |                   |                    |
+--------v-------+  +--------v-------+  +---------v-------+
| Identity Svc   |  | Claims Svc     |  | Document Svc    |
| /auth/*        |  | /claims/*      |  | /documents/*    |
| JWT issue      |  | FNOL + FSM     |  | Upload, Blob    |
+----------------+  +-------+--------+  +-----------------+
                            |
         +------------------+------------------+
         |                  |                  |
+--------v-------+  +-------v--------+  +------v----------+
| Adjudication   |  | Fraud Service  |  | Notification Svc|
| NRules engine  |  | Scoring        |  | Email / SMS     |
+----------------+  +----------------+  +-----------------+
         |
+--------v-------+
| Payment Svc    |
| Disbursement   |
+--------+-------+
         |
         +--- Azure Service Bus (async events) ---+
                                                  |
                              (NotificationSvc, ClaimsSvc, ReportingSvc subscribe)

All services read from own SQL DB.
All services write events to Azure Service Bus.
Redis Cache shared for session and frequently-read policy data.
Azure Key Vault provides all secrets/connection strings.
```

---

## 11. Claims Lifecycle State Machine

```
                    [Customer Action]
                          |
                          v
                     +----------+
                     |  DRAFT   |  (optional: save incomplete FNOL)
                     +----+-----+
                          |  Customer submits
                          v
                    +-----------+
                    | SUBMITTED |  --> Notification: "Claim received, ID: ECL-2026-XXXX"
                    +-----+-----+
                          |  System assigns case team (auto)
                          v
                   +------------+
                   | UNDER      |  --> Notification: "Assigned to team"
                   | REVIEW     |
                   +-----+------+
                         |
          +--------------+---------------+
          |                              |
          v                              v
  +------------------+          +------------------+
  | PENDING_DOCUMENTS|          |   FRAUD           |
  | (Adjuster needs  |          |   SUSPECTED       |
  |  more docs)      |          | (Score > 80)      |
  +--------+---------+          +------------------+
           | Customer uploads
           v
      [Back to UNDER_REVIEW]
           |
           | Adjudicator decides
           +------------------+
           |                  |
           v                  v
     +----------+       +-----------+
     | ADJUDI-  |       | REJECTED  |  --> Notification with reason + policy clause
     | CATED    |       +-----------+
     | (Approved)|
     +-----+----+
           |  Payment Service processes
           v
     +----------+
     | SETTLED  |  --> Notification: "Payment of $X disbursed"
     +----------+
```

---

## 12. Assumptions Log

| ID | Assumption | Impact if Wrong |
|---|---|---|
| A01 | YCompany uses Azure as its cloud provider | Architecture needs to change for AWS/GCP |
| A02 | Policy management system exists and exposes REST APIs | Integration approach changes to file-based or direct DB |
| A03 | US-based claims only; USD currency throughout | Multi-currency support needed if expanded |
| A04 | English only; no localization required | Add localization layer (i18n) to frontend and notifications |
| A05 | Mobile coverage via responsive web; no native app | React Native or MAUI app would be required |
| A06 | Car rental partner offers an API for booking | Manual booking flow required if no API |
| A07 | Fraud detection is rule-based; ML is Phase 2 | ML pipeline needed from day 1 if rule-based insufficient |
| A08 | Claims volume: up to 10,000/day at peak | Infrastructure sizing needs revisiting |
| A09 | Average document size: 5 MB; max 10 MB | Blob storage cost and upload time estimates change |
| A10 | SMS gateway is Twilio or Azure Communication Services | Different SDK/integration for other providers |
| A11 | 7-year document retention per IRDAI (Indian regulations cited) | Case study says US-based; if US, NAIC regulations apply instead |
| A12 | Payments via ACH/wire transfer (electronic); no cheques | Payment gateway integration changes |
| A13 | Partner workshops authenticate via separate credentials | SSO integration for partners may be required |
| A14 | Reports are pre-defined; no ad-hoc query builder | Business intelligence tool needed if ad-hoc required |
| A15 | Disaster recovery site in a secondary Azure region | Cost increases; RTO/RPO targets may change |

---

*Document Version: 1.0 | Date: July 2026 | Status: Draft for Panel Review*
*Companion: Requirement-HLD.md (High Level Design)*
