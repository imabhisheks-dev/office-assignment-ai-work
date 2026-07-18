# YCompany — eClaims Platform
# DAR: Document Management System and Workflow Engine Selection

**Nagarro Software Pvt. Ltd.**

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

1. Introduction
   - 1.1 Objective and Scope of Document
2. Requirements at a Glance
3. Available Tools
   - 3.1 Document Management System (DMS) Options
     - 3.1.1 Azure Blob Storage + Azure Cognitive Search
     - 3.1.2 SharePoint Online
     - 3.1.3 OpenText Content Suite
     - 3.1.4 Laserfiche
   - 3.2 Workflow Engine Options
     - 3.2.1 Azure Durable Functions
     - 3.2.2 Camunda BPM
     - 3.2.3 Windows Workflow Foundation (WF)
     - 3.2.4 Azure Logic Apps
4. Comparison Analysis
   - 4.1 Point Matrix
   - 4.2 DMS Comparison
   - 4.3 Workflow Engine Comparison
5. Recommendation
6. Assumptions
7. Risks
8. Appendix
   - 8.1 References

---

## 1 Introduction

The eClaims modernization initiative for YCompany requires two foundational platform decisions that significantly impact the system's architecture, cost, operational complexity, and long-term maintainability:

1. **Document Management System (DMS):** eClaims must securely store, manage, and retrieve all claim-related documents (police reports, accident photos, repair estimates, work orders, payment receipts) with a minimum 7-year retention period for compliance and auditing.

2. **Workflow Engine:** The claims lifecycle involves multiple steps, roles, and asynchronous transitions (FNOL -> Case Assignment -> Survey -> Adjudication -> Payment -> Notification). A workflow engine orchestrates these steps reliably, handles failures, and provides visibility into process state.

This DAR documents the analysis of available tools for both decisions and provides a structured recommendation based on weighted criteria.

### 1.1 Objective and Scope of Document

The objective of this DAR is to:
- Evaluate 4 tools for the DMS decision
- Evaluate 4 tools for the Workflow Engine decision
- Provide a weighted comparison matrix for each
- Recommend the optimal tool for each decision with justification
- Document assumptions, risks, and pricing

This analysis is scoped to tools compatible with the chosen cloud platform (Azure) and application stack (.NET 8 + ASP.NET Core).

---

## 2 Requirements at a Glance

### DMS Requirements (from eClaims Case Study)

| Requirement | Detail |
|---|---|
| Document types | PDF, JPG, PNG, HEIC (police reports, photos, estimates, work orders) |
| Max file size | 10 MB per document |
| Retention | Minimum 7 years; automated deletion after retention period |
| Security | Encryption at rest; role-based document access; virus scanning |
| Search | Full-text search across document metadata and extracted text (OCR) |
| Audit | Immutable access log for every document view/download (compliance) |
| Scale | Up to 10,000 documents/day; petabyte-scale long-term archive |
| Integration | Native .NET SDK; no manual portal required for app integration |
| Compliance | Documents must not leave US Azure regions |

### Workflow Engine Requirements (from eClaims Case Study)

| Requirement | Detail |
|---|---|
| Long-running workflows | Claims can take days to weeks; engine must persist state durably |
| Stateful orchestration | Track current step, assigned users, and waiting conditions |
| Human task support | Adjuster and Surveyor steps require human action before proceeding |
| Retry and compensation | On failure, retry or compensate (rollback) previous steps |
| Async integration | Must integrate with Azure Service Bus for event-driven steps |
| .NET native | Should be embeddable in ASP.NET Core; no separate server license if possible |
| Visibility | Monitor active workflow instances; detect stuck or overdue claims |
| Configurability | Business rules configurable without code redeployment |

---

## 3 Available Tools

### 3.1 Document Management System (DMS) Options

#### 3.1.1 Azure Blob Storage + Azure Cognitive Search

Azure Blob Storage is a massively scalable, cloud-native object storage service. Combined with Azure Cognitive Search (full-text indexing + OCR), Azure AI Document Intelligence (form extraction), and Azure Purview (data governance and retention), it forms a complete DMS stack natively on Azure.

**Features:**
- Tiered storage (Hot / Cool / Archive) for cost optimization by document age
- Built-in encryption at rest (AES-256) and in transit (TLS)
- Lifecycle management policies for automated retention and deletion
- SAS (Shared Access Signature) URL generation for time-limited secure access
- Azure Defender for Storage: real-time malware scanning on upload
- Azure Cognitive Search: full-text search, OCR indexing, semantic ranking
- Azure Purview: data classification, lineage, and retention policy enforcement
- Private Endpoint support: documents never traverse public internet
- Native .NET SDK (`Azure.Storage.Blobs`, `Azure.Search.Documents`)

**Pricing (indicative, Azure East US):**

| Component | Cost |
|---|---|
| Blob Storage (Hot tier, LRS) | ~$0.018 / GB / month |
| Blob Storage (Cool tier, for aged docs) | ~$0.01 / GB / month |
| Azure Cognitive Search (Basic) | ~$75 / month |
| Azure AI Document Intelligence | ~$1.50 / 1000 pages OCR |
| Azure Defender for Storage | ~$0.02 / 10K transactions |
| **Estimated monthly (10TB, 500K docs)** | **~$250 / month** |

#### 3.1.2 SharePoint Online

Microsoft SharePoint Online is an enterprise content management platform used widely across insurance companies. It provides document libraries, versioning, metadata tagging, retention policies, and deep Microsoft 365 integration.

**Features:**
- Document libraries with custom metadata columns
- Retention labels and policies (Microsoft Purview integration)
- Version history and check-in/check-out
- SharePoint Search (full-text, metadata)
- Power Automate integration for workflow triggers
- Microsoft Graph API for programmatic access
- Native audit logging and eDiscovery support
- SSO with Azure AD

**Limitations for eClaims:**
- Designed for human/browser access; API integration is possible but secondary
- Per-user license cost adds up with 200M potential customers (separate storage needed for customer docs)
- Not designed for high-volume programmatic upload (claims automation requires thousands/day)
- Less suitable for binary blob storage at petabyte scale

**Pricing:**

| Component | Cost |
|---|---|
| SharePoint Online Plan 2 | ~$10 / user / month |
| Internal users only (100 users) | ~$1,000 / month |
| Additional storage (1 TB increments) | ~$200 / TB / month |
| **Estimated monthly** | **~$3,000+ / month** |

#### 3.1.3 OpenText Content Suite

OpenText Content Suite is an enterprise-grade ECM (Enterprise Content Management) platform widely adopted in the insurance and financial services industry. It offers advanced document management, records management, full-text search, and compliance features.

**Features:**
- Advanced records management with WORM (Write Once Read Many) storage
- Full-text search with intelligent classification
- Workflow integration (OpenText Process Suite)
- Regulatory compliance: SEC 17a-4, FINRA, GDPR, HIPAA
- Document transformation (PDF/A for archival)
- REST API for programmatic access
- On-premise and cloud deployment options

**Limitations for eClaims:**
- Significant licensing and implementation cost
- Longer implementation timeline; requires specialized OpenText expertise
- Heavier operational overhead than cloud-native alternatives
- Integration with .NET requires additional middleware

**Pricing:**

| Component | Cost |
|---|---|
| OpenText SaaS license | ~$50,000 – $200,000 / year (enterprise) |
| Implementation/integration | ~$100,000 – $300,000 one-time |
| Annual maintenance | ~15–20% of license |
| **Estimated annual** | **~$200,000+ / year** |

#### 3.1.4 Laserfiche

Laserfiche is a mid-market ECM platform popular in government and insurance sectors. It provides document capture, workflow automation, records management, and compliance features.

**Features:**
- Document capture with OCR and auto-classification
- Retention and disposition schedules
- Audit trail for all document access
- Laserfiche Forms for structured data capture
- REST API (Laserfiche API)
- Cloud-hosted (Laserfiche Cloud) or on-premise
- Role-based security and encryption

**Limitations for eClaims:**
- Less native cloud integration than Azure-first alternatives
- Limited .NET SDK; requires REST API calls with manual integration code
- Mid-market product; may not scale to YCompany's 200M customer document volume
- Separate license cost adds to total solution cost

**Pricing:**

| Component | Cost |
|---|---|
| Laserfiche Cloud (per-user or volume) | ~$50 – $150 / user / month |
| 100 internal users | ~$5,000 – $15,000 / month |
| **Estimated annual** | **~$60,000 – $180,000 / year** |

---

### 3.2 Workflow Engine Options

#### 3.2.1 Azure Durable Functions

Azure Durable Functions is a serverless extension of Azure Functions that enables writing stateful, long-running, fault-tolerant workflows in code (C#, JavaScript, Python). Workflows persist state in Azure Storage automatically.

**Features:**
- Stateful orchestration: functions can wait days/weeks for human input (external events)
- Built-in retry, timeout, and compensation support
- Fan-out/fan-in pattern for parallel processing
- Durable Entity pattern for stateful objects (e.g., claim counters)
- Monitor pattern for polling long-running operations
- Integrates natively with Azure Service Bus via bindings
- Code-first in C#; no separate BPMN designer required
- Scales automatically; no server management
- Cost: pay per execution (serverless)

**Pricing:**

| Component | Cost |
|---|---|
| Execution charges | $0.20 / million executions |
| Duration charges | $0.000016 / GB-second |
| Azure Storage (state persistence) | ~$0.045 / 10K operations |
| **Estimated monthly (10K claims/day)** | **~$50 – $150 / month** |

#### 3.2.2 Camunda BPM

Camunda is an open-source BPMN 2.0 workflow and decision automation platform. It provides a visual process modeler, REST API, and embedded Java/Spring engine. Camunda 8 (SaaS) uses Zeebe as its cloud-native workflow engine.

**Features:**
- BPMN 2.0 visual process modeling (Camunda Modeler)
- Human task management with Tasklist UI
- Decision tables (DMN) for business rules
- REST API for process instantiation and task management
- Open-source (self-hosted) or Camunda 8 SaaS
- Strong audit trail and history
- .NET client available (`Zeebe.Client` for Camunda 8)

**Limitations for eClaims:**
- Java/Spring is the primary ecosystem; .NET support is via gRPC client (less mature)
- Self-hosted Camunda requires separate server infrastructure and operational expertise
- Camunda 8 SaaS pricing is significant for high-volume use
- BPMN modeling adds value for business visibility but adds a learning curve for .NET teams

**Pricing:**

| Component | Cost |
|---|---|
| Camunda 8 SaaS (Starter) | Free up to 5 collaborators |
| Camunda 8 SaaS (Professional) | ~$99 / month (limited) |
| Camunda 8 SaaS (Enterprise) | Custom pricing (~$50,000+ / year) |
| Self-hosted (open source) | Free license; infra cost ~$500/month |

#### 3.2.3 Windows Workflow Foundation (WF)

Windows Workflow Foundation is a Microsoft .NET framework component for building workflow-enabled applications. It uses XAML-based workflow definitions and is deeply integrated with the .NET ecosystem.

**Features:**
- Code or designer-based workflow definition
- Activity library for common patterns
- Persistence via SQL Server
- Integration with WCF for service-based workflows
- Familiar to .NET developers

**Limitations for eClaims:**
- **Deprecated in .NET Core / .NET 5+** — WF runs only on .NET Framework 4.x
- Not supported on .NET 8 (the chosen platform for eClaims)
- Community port `CoreWF` exists but is not Microsoft-supported
- Not suitable for cloud-native, containerized microservices architecture
- No active development or new features from Microsoft

**Pricing:** Free (included in .NET Framework license)

#### 3.2.4 Azure Logic Apps

Azure Logic Apps is a low-code/no-code cloud workflow service for integrating applications, data, services, and systems. It provides 400+ connectors and a visual designer.

**Features:**
- Visual workflow designer (no code required)
- 400+ built-in connectors (Service Bus, SQL, Blob, email, SAP, Salesforce)
- Long-running stateful workflows (Standard tier)
- Built-in retry and error handling
- Managed identity for secure Azure resource access
- Monitoring and run history in Azure Portal

**Limitations for eClaims:**
- Low-code model reduces flexibility for complex business logic (adjudication rules)
- Performance overhead vs code-first approaches
- Cost increases with connector call volume at scale
- Business logic expressed in JSON/designer; harder to unit test and version-control
- Not ideal for embedding complex adjudication rule evaluation

**Pricing:**

| Component | Cost |
|---|---|
| Logic Apps Standard (WF unit) | ~$0.163 / 1000 runs |
| Connector calls | ~$0.000025 / action |
| **Estimated monthly (10K claims/day)** | **~$200 – $500 / month** |

---

## 4 Comparison Analysis

### 4.1 Point Matrix

Each tool is scored 1–5 per attribute (5 = best). Final score = sum of (score x weight).

**Evaluation Attributes and Weights:**

| # | Attribute | Weight (%) | Description |
|---|---|---|---|
| 1 | Feature Completeness | 25 | Does the tool meet all stated requirements? |
| 2 | Azure / .NET Integration | 20 | Native SDK, first-class Azure support, ease of integration |
| 3 | Licensing Cost | 15 | Total cost of ownership at eClaims scale |
| 4 | Operational Complexity | 15 | Ease of deployment, management, monitoring |
| 5 | Compliance / Audit Support | 15 | Retention, audit trail, encryption, regulatory controls |
| 6 | Vendor / Community Support | 10 | Long-term viability, active development, documentation |
| **Total** | | **100%** | |

### 4.2 DMS Comparison

| Attribute | Weight | Azure Blob + Search | SharePoint Online | OpenText Content Suite | Laserfiche |
|---|---|---|---|---|---|
| Feature Completeness | 25% | 5 | 3 | 5 | 4 |
| Azure / .NET Integration | 20% | 5 | 4 | 2 | 2 |
| Licensing Cost | 15% | 5 | 3 | 1 | 2 |
| Operational Complexity | 15% | 5 | 3 | 2 | 3 |
| Compliance / Audit Support | 15% | 4 | 4 | 5 | 4 |
| Vendor Support | 10% | 5 | 5 | 4 | 3 |
| **Weighted Score** | | **4.85** | **3.55** | **3.10** | **3.00** |

**Score Calculation (Azure Blob + Search):**
- Feature Completeness: 5 x 0.25 = 1.25
- Azure Integration: 5 x 0.20 = 1.00
- Licensing Cost: 5 x 0.15 = 0.75
- Operational Complexity: 5 x 0.15 = 0.75
- Compliance: 4 x 0.15 = 0.60
- Vendor Support: 5 x 0.10 = 0.50
- **Total = 4.85 / 5.00**

### 4.3 Workflow Engine Comparison

| Attribute | Weight | Azure Durable Functions | Camunda BPM | Windows WF | Azure Logic Apps |
|---|---|---|---|---|---|
| Feature Completeness | 25% | 5 | 5 | 2 | 4 |
| Azure / .NET Integration | 20% | 5 | 3 | 1 | 5 |
| Licensing Cost | 15% | 5 | 3 | 5 | 4 |
| Operational Complexity | 15% | 5 | 3 | 2 | 4 |
| Compliance / Audit Support | 15% | 4 | 4 | 3 | 4 |
| Vendor Support | 10% | 5 | 4 | 1 | 5 |
| **Weighted Score** | | **4.85** | **3.70** | **2.25** | **4.20** |

**Score Calculation (Azure Durable Functions):**
- Feature Completeness: 5 x 0.25 = 1.25
- Azure Integration: 5 x 0.20 = 1.00
- Licensing Cost: 5 x 0.15 = 0.75
- Operational Complexity: 5 x 0.15 = 0.75
- Compliance: 4 x 0.15 = 0.60
- Vendor Support: 5 x 0.10 = 0.50
- **Total = 4.85 / 5.00**

---

## 5 Recommendation

### 5.1 Document Management System

**Recommended: Azure Blob Storage + Azure Cognitive Search + Azure Purview**

Azure Blob Storage with the supporting Azure-native services achieves the highest weighted score (4.85 / 5.00) and is the clear winner for the following reasons:

1. **Native integration:** The `Azure.Storage.Blobs` and `Azure.Search.Documents` NuGet packages provide first-class .NET SDK support. Zero middleware or translation layer required.
2. **Cost at scale:** At ~$250/month for 10 TB + 500K documents, it is an order of magnitude cheaper than SharePoint, OpenText, or Laserfiche at equivalent scale.
3. **Compliance controls:** Azure Purview provides automated retention policy enforcement (7-year retention, auto-deletion). Azure Defender for Storage provides real-time malware scanning. Azure Blob Storage supports immutability policies (WORM) for regulatory compliance.
4. **Operational simplicity:** Fully managed service; no servers to patch or scale. Lifecycle management policies automatically tier documents from Hot to Cool to Archive as they age, reducing cost automatically.
5. **Security:** Private Endpoints ensure documents never traverse the public internet. SAS tokens provide time-limited access URLs. Encryption at rest (AES-256) is default.

### 5.2 Workflow Engine

**Recommended: Azure Durable Functions (Orchestration) + NRules (Business Rules)**

Azure Durable Functions achieves the highest weighted score (4.85 / 5.00) and is recommended for orchestrating the claims lifecycle. NRules is used within the Adjudication step for evaluating business rules.

1. **Long-running state:** Durable Functions persist orchestration state to Azure Storage. A claim workflow can wait for a human action (adjudicator decision) for days without consuming compute resources — ideal for eClaims.
2. **Code-first in C#:** The entire workflow is expressed as C# code, inheriting all the benefits of unit testing, version control, code review, and IDE tooling. No BPMN XML or XAML required.
3. **Native Azure integration:** Built-in triggers and bindings for Azure Service Bus, enabling seamless integration with the event-driven architecture.
4. **Serverless cost model:** Pay only for executions; no dedicated workflow server to run, patch, or scale.
5. **NRules for business rules:** Adjudication rules (coverage check, deductible application, fraud gate, auto-approval) are expressed as declarative rule classes in NRules. Rules can be updated and unit-tested independently without changing the orchestration code.

**Combined Workflow Pattern:**
```
[ClaimSubmitted event]
     |
[Durable Orchestrator: ClaimsLifecycleOrchestrator]
     |
     +--> [Activity: AssignCaseTeam]
     +--> [WaitForExternalEvent: SurveyorSubmitsAssessment]
     +--> [Activity: RunFraudScoring]
     +--> [Activity: AdjudicateClaim (NRules engine)]
     +--> [WaitForExternalEvent: AdjusterConfirmsDecision]
     +--> [Activity: InitiatePayment]
     +--> [Activity: NotifyAllParties]
     +--> [Activity: MarkClaimSettled]
```

---

## 6 Assumptions

1. Azure is the target cloud platform; the recommendations are optimized for Azure-native services.
2. The .NET 8 + ASP.NET Core stack is confirmed as the application platform.
3. Document volume at steady state is approximately 10,000 documents/day; peak is 3x (30,000/day).
4. Claims may remain open for up to 90 days; the workflow engine must persist state across this duration.
5. Internal users (Adjusters, Case Managers) are 100-500 concurrent at peak; customer access is significantly higher (10,000+).
6. The 7-year document retention period is based on standard insurance regulatory requirements; legal review should confirm the exact US state regulations applicable to YCompany.
7. Adjudication rules are expected to change 2-4 times per year; business analysts will define rules; they do not write code.
8. The team has .NET expertise; no Java (Camunda) or XAML (WF) skills are available.
9. OpenText and Laserfiche are included for completeness; they are commonly used in insurance enterprises and are relevant points of comparison for a client audience.
10. NRules is licensed under Apache 2.0 (open source); no commercial licensing required.

---

## 7 Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Azure Blob Storage does not provide BPMN visual process diagrams for business stakeholder review | Low | Low | Use Application Insights + custom dashboard to visualize claim workflow state; Camunda Modeler can be used offline to document BPMN for documentation purposes only |
| Azure Durable Functions cold start delay on first invocation after idle | Low | Medium | Use Premium Plan or keep-warm pings to eliminate cold starts in production |
| NRules rule complexity grows to unmanageable levels over time | Medium | Medium | Enforce rule naming convention and unit test coverage for every rule; review rules quarterly |
| Azure Cognitive Search index refresh lag (near real-time, not real-time) | Low | Low | 5-minute index refresh is acceptable; for immediate lookup use primary SQL metadata |
| Regulatory requirement changes beyond 7-year retention | Low | Medium | Azure Purview retention policies can be updated without code changes |
| Durable Functions state storage in Azure Storage becomes a bottleneck | Low | High | Use Netherite backend (Event Hubs-based) instead of Azure Storage backend for very high throughput scenarios |
| NRules does not support hot-reload of rules without restart | Medium | Medium | Package rules as a separate NuGet library; deploy new rule sets via rolling pod restart on AKS (zero-downtime) |

---

## 8 Appendix

### 8.1 References

1. Azure Blob Storage Documentation — https://learn.microsoft.com/en-us/azure/storage/blobs/
2. Azure Cognitive Search Documentation — https://learn.microsoft.com/en-us/azure/search/
3. Azure Purview (Microsoft Purview) — https://learn.microsoft.com/en-us/purview/
4. Azure Durable Functions Documentation — https://learn.microsoft.com/en-us/azure/azure-functions/durable/
5. Durable Functions Patterns — https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview
6. NRules GitHub — https://github.com/NRules/NRules
7. Camunda 8 Documentation — https://docs.camunda.io/
8. Azure Logic Apps Documentation — https://learn.microsoft.com/en-us/azure/logic-apps/
9. SharePoint Online Documentation — https://learn.microsoft.com/en-us/sharepoint/
10. OpenText Content Suite — https://www.opentext.com/products/content-suite-platform
11. Laserfiche Cloud — https://www.laserfiche.com/products/laserfiche-cloud/
12. Azure Defender for Storage — https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-storage-introduction

---

## 6 Assumptions

*<Assumptions made during this analysis>*

1. 
2. 
3. 
4. 

---

## 7 Risks

*<Detail out any risks involved>*

---

## 8 Appendix

### 8.1 References

*<Any reference>*

1. 
2. 
3. 
4. 