# eClaims Promotion Assignment — Solution Plan
**Author:** Abhishek Singh | **Date:** July 2026 | **Skill:** 3.3-DOTNET-WEB

---

## 1. Assignment Completion Status

| # | Deliverable | Status | File |
|---|---|---|---|
| Q1 | Solution Approach Document | DONE | `COE-A&S-RFP Solution Approach Template v1.0.md` |
| Q2 | Estimation Sheet | PENDING | Use `COE-Estimates-Template.xltm` (Excel) |
| Q3 | DAR Document | DONE | `PromotionAssignment-StaffEngineer2SeniorStaffEngineer-DAR Template.md` |
| Q4 | Working POC (.NET) | PENDING | To be created — see plan below |
| Support | HLD Reference | DONE | `Requirement-HLD.md` |
| Support | LLD Reference | DONE | `Requirement-LLD.md` |
| Support | General Document | DONE | `PromotionAssignment-StaffEngineer2SeniorStaffEngineer-General Document.md` |

---

## 2. Q2 — Estimation: What to Do in Excel

Open `COE-Estimates-Template.xltm` and follow these steps:

1. Open **Estimation Support Settings** — fill in: Project Name = "eClaims", Client = "YCompany", Date, Author
2. Rename the 6 phases to match:
   - Phase 1: Requirements Specifications and System Design
   - Phase 2: Implementation
   - Phase 3: Testing
   - Phase 4: UAT
   - Phase 5: Documentation, Go-Live and Transition
   - Phase 6: Project Management and Coordination
3. Use **Add Task / Add Activity** buttons (do NOT insert rows manually)
4. Fill effort per the numbers in `Requirement-LLD.md` Section 3.2 (~980 PDs total)
5. Add a **Resource Plan tab** listing roles, count, duration
6. Add a **Schedule tab** with a simple Gantt (14 months)

Key numbers to enter:

| Phase | Suggested Total PDs |
|---|---|
| Phase 1 | 120 |
| Phase 2 | 480 |
| Phase 3 | 200 |
| Phase 4 | 60 |
| Phase 5 | 40 |
| Phase 6 | 80 |

---

## 3. Q4 — POC Solution Plan

### 3.1 What to Build

A **minimal but well-structured .NET 8 solution** demonstrating the eClaims system architecture. The panel evaluates **design quality and structure**, not feature completeness.

**Build this — 6 key flows:**

| Flow | What It Shows |
|---|---|
| Submit a Claim (FNOL) | Layered architecture: Controller -> Service -> Repository -> DB |
| Get Claim Status | REST API design, proper HTTP status codes |
| Upload Document | External service abstraction via interface |
| Adjudicate a Claim | Business logic in service layer, NRules or simple rule evaluation |
| Role-Based Access | `[Authorize(Roles = "Adjuster")]` on protected endpoints |
| List Claims with Paging | Query pattern, pagination, filtering |

**Skip these (mention in README):**
- Full auth flow (stub JWT middleware)
- All 3 portals (Customer Portal only)
- Real Azure Blob Storage (use a local `IDocumentStorageService` stub)
- Reporting, fraud scoring, payment service

---

### 3.2 Solution Structure

```
c:\as7\repo\promo-work\eClaims\
|
+-- eClaims.sln
|
+-- src/
|   +-- eClaims.Web/               ASP.NET Core MVC (Customer Portal UI)
|   +-- eClaims.Api/               ASP.NET Core Web API (REST endpoints)
|   +-- eClaims.Application/       Business logic, interfaces, DTOs, validators
|   +-- eClaims.Domain/            Entities, enums, domain events, exceptions
|   +-- eClaims.Infrastructure/    EF Core, repositories, stub external services
|
+-- tests/
|   +-- eClaims.UnitTests/         xUnit unit tests for services and validators
|   +-- eClaims.IntegrationTests/  WebApplicationFactory API integration tests
|
+-- docker-compose.yml             API + SQL Server (LocalDB fallback if no Docker)
+-- README.md                      Build, run, test instructions
```

---

### 3.3 Step-by-Step Build Plan

#### Step 1 — Scaffold Solution and Projects

```powershell
cd c:\as7\repo\promo-work
dotnet new sln -n eClaims
mkdir eClaims

cd eClaims
dotnet new classlib  -n eClaims.Domain         -f net8.0 -o src/eClaims.Domain
dotnet new classlib  -n eClaims.Application    -f net8.0 -o src/eClaims.Application
dotnet new classlib  -n eClaims.Infrastructure -f net8.0 -o src/eClaims.Infrastructure
dotnet new webapi    -n eClaims.Api            -f net8.0 -o src/eClaims.Api
dotnet new mvc       -n eClaims.Web            -f net8.0 -o src/eClaims.Web

dotnet new xunit     -n eClaims.UnitTests      -f net8.0 -o tests/eClaims.UnitTests
dotnet new xunit     -n eClaims.IntegrationTests -f net8.0 -o tests/eClaims.IntegrationTests

dotnet sln add src/eClaims.Domain/eClaims.Domain.csproj
dotnet sln add src/eClaims.Application/eClaims.Application.csproj
dotnet sln add src/eClaims.Infrastructure/eClaims.Infrastructure.csproj
dotnet sln add src/eClaims.Api/eClaims.Api.csproj
dotnet sln add src/eClaims.Web/eClaims.Web.csproj
dotnet sln add tests/eClaims.UnitTests/eClaims.UnitTests.csproj
dotnet sln add tests/eClaims.IntegrationTests/eClaims.IntegrationTests.csproj
```

#### Step 2 — Add Project References

```powershell
# Application depends on Domain
dotnet add src/eClaims.Application reference src/eClaims.Domain

# Infrastructure depends on Application (implements its interfaces)
dotnet add src/eClaims.Infrastructure reference src/eClaims.Application

# API depends on Application and Infrastructure
dotnet add src/eClaims.Api reference src/eClaims.Application
dotnet add src/eClaims.Api reference src/eClaims.Infrastructure

# Web (MVC) depends on Application and Infrastructure
dotnet add src/eClaims.Web reference src/eClaims.Application
dotnet add src/eClaims.Web reference src/eClaims.Infrastructure

# Test projects
dotnet add tests/eClaims.UnitTests reference src/eClaims.Application
dotnet add tests/eClaims.UnitTests reference src/eClaims.Domain
dotnet add tests/eClaims.IntegrationTests reference src/eClaims.Api
```

#### Step 3 — Add NuGet Packages

```powershell
# Infrastructure
dotnet add src/eClaims.Infrastructure package Microsoft.EntityFrameworkCore.SqlServer
dotnet add src/eClaims.Infrastructure package Microsoft.EntityFrameworkCore.Tools
dotnet add src/eClaims.Infrastructure package Microsoft.EntityFrameworkCore.InMemory

# Application
dotnet add src/eClaims.Application package FluentValidation
dotnet add src/eClaims.Application package FluentValidation.DependencyInjectionExtensions
dotnet add src/eClaims.Application package AutoMapper

# API
dotnet add src/eClaims.Api package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add src/eClaims.Api package Swashbuckle.AspNetCore
dotnet add src/eClaims.Api package Serilog.AspNetCore

# Test
dotnet add tests/eClaims.UnitTests package Moq
dotnet add tests/eClaims.UnitTests package FluentAssertions
dotnet add tests/eClaims.IntegrationTests package Microsoft.AspNetCore.Mvc.Testing
```

---

### 3.4 Files to Create Per Layer

#### eClaims.Domain

| File | Content |
|---|---|
| `Entities/Claim.cs` | Claim entity with ClaimId, PolicyId, CustomerId, Status, IncidentDate, etc. |
| `Entities/ClaimDocument.cs` | Document metadata entity |
| `Entities/AdjudicationDecision.cs` | Adjudication result entity |
| `Entities/User.cs` | User entity |
| `Enums/ClaimStatus.cs` | Draft, Submitted, UnderReview, PendingDocuments, Adjudicated, Settled, Rejected |
| `Enums/ClaimType.cs` | AutoDamage, Theft, TotalLoss, Windscreen |
| `Events/ClaimSubmittedEvent.cs` | Domain event (ClaimId, CustomerId, Timestamp) |
| `Events/ClaimAdjudicatedEvent.cs` | Domain event (ClaimId, Decision, Amount) |
| `Exceptions/ClaimNotFoundException.cs` | Typed exception |
| `Exceptions/PolicyNotCoveredException.cs` | Typed exception |

#### eClaims.Application

| File | Content |
|---|---|
| `Interfaces/IClaimsRepository.cs` | GetById, GetByCustomer, Add, Update |
| `Interfaces/IDocumentStorageService.cs` | UploadAsync(stream, filename) -> string blobUri |
| `Interfaces/INotificationService.cs` | SendAsync(userId, message, channel) |
| `Services/ClaimsService.cs` | SubmitClaim, GetClaim, UpdateStatus, ListClaims |
| `Services/AdjudicationService.cs` | AdjudicateClaim with rule evaluation |
| `Services/DocumentService.cs` | UploadDocument, GetDocumentUrl |
| `DTOs/ClaimDto.cs` | Response DTO |
| `DTOs/SubmitClaimRequest.cs` | Input DTO with FluentValidation |
| `DTOs/AdjudicateClaimRequest.cs` | Decision + amount + reason |
| `DTOs/PagedResult.cs` | Generic paging wrapper |
| `Validators/SubmitClaimRequestValidator.cs` | FluentValidation rules |
| `Mappings/ClaimProfile.cs` | AutoMapper: Claim -> ClaimDto |
| `DependencyInjection.cs` | AddApplicationServices() extension method |

#### eClaims.Infrastructure

| File | Content |
|---|---|
| `Persistence/EClaimsDbContext.cs` | DbContext with Claims, Documents, Decisions DbSets |
| `Persistence/Configurations/ClaimConfiguration.cs` | EF Fluent API: table name, indexes, max lengths |
| `Persistence/Repositories/ClaimsRepository.cs` | IClaimsRepository implementation using EF Core |
| `ExternalServices/StubDocumentStorageService.cs` | IDocumentStorageService stub (saves to local disk) |
| `ExternalServices/ConsoleNotificationService.cs` | INotificationService stub (logs to console) |
| `DependencyInjection.cs` | AddInfrastructureServices() extension method |

#### eClaims.Api

| File | Content |
|---|---|
| `Controllers/ClaimsController.cs` | POST /claims, GET /claims/{id}, GET /claims, PUT /claims/{id}/status |
| `Controllers/DocumentsController.cs` | POST /claims/{id}/documents |
| `Controllers/AdjudicationController.cs` | POST /claims/{id}/adjudicate (Adjuster role) |
| `Middleware/ExceptionHandlingMiddleware.cs` | Maps domain exceptions to HTTP 404/422/409 |
| `Program.cs` | DI wiring, Swagger, JWT stub auth, Serilog |
| `appsettings.json` | ConnectionStrings, JwtSettings |

#### eClaims.UnitTests

| File | Content |
|---|---|
| `Services/ClaimsServiceTests.cs` | Tests for SubmitClaim, GetClaim, invalid policy |
| `Services/AdjudicationServiceTests.cs` | Tests for approve, reject, fraud gate, auto-approve |
| `Validators/SubmitClaimRequestValidatorTests.cs` | Tests for required fields, date validation |

---

### 3.5 Key Code Patterns to Demonstrate

These patterns are what the panel specifically looks for in a Senior Staff Engineer submission:

#### Pattern 1 — Clean Layered Architecture
```
Controller receives HTTP request
  -> calls IClaimsService (Application layer interface)
     -> ClaimsService (Application layer) applies business logic
        -> calls IClaimsRepository (infrastructure interface)
           -> ClaimsRepository (Infrastructure) hits EF Core / SQL
```
Controller NEVER touches DbContext. Business logic NEVER in Controller.

#### Pattern 2 — Dependency Injection Throughout
```csharp
// Program.cs
builder.Services.AddApplicationServices();   // from Application DI extension
builder.Services.AddInfrastructureServices(builder.Configuration); // from Infrastructure

// ClaimsController constructor
public ClaimsController(IClaimsService claimsService) { ... }

// NEVER: var svc = new ClaimsService(new ClaimsRepository(...));
```

#### Pattern 3 — Proper HTTP Status Codes
```csharp
// 201 Created with Location header on POST
return CreatedAtAction(nameof(GetClaim), new { claimId = result.ClaimId }, result);

// 404 on not found
if (claim == null) return NotFound();

// 422 on validation failure (FluentValidation auto-handles via filter)
// 403 on role check: [Authorize(Roles = "Adjuster")]
```

#### Pattern 4 — Interface Abstraction for External Services
```csharp
// Application layer defines the contract
public interface IDocumentStorageService
{
    Task<string> UploadAsync(Stream stream, string fileName, string contentType);
}

// Infrastructure layer has the real (or stub) implementation
public class StubDocumentStorageService : IDocumentStorageService
{
    public Task<string> UploadAsync(Stream stream, string fileName, string contentType)
        => Task.FromResult($"local://docs/{Guid.NewGuid()}/{fileName}");
}

// Tests inject a mock — no real Azure Blob dependency
```

#### Pattern 5 — Business Logic in Service, Not Controller
```csharp
// WRONG (controller decides business rules):
if (request.Amount < 500 && fraudScore < 20)
    claim.Status = ClaimStatus.Adjudicated;

// CORRECT (AdjudicationService decides):
public AdjudicationDecisionDto AdjudicateClaim(Guid claimId, AdjudicateClaimRequest request)
{
    var claim = _repo.GetById(claimId);
    var decision = _rulesEngine.Evaluate(claim, request);   // business logic here
    claim.ApplyDecision(decision);
    _repo.Update(claim);
    return _mapper.Map<AdjudicationDecisionDto>(decision);
}
```

---

### 3.6 README Checklist (Must Include)

```markdown
## eClaims POC — Build and Run

### Prerequisites
- .NET 8 SDK
- SQL Server LocalDB (or Docker for full SQL Server)

### Run with LocalDB
```powershell
cd src/eClaims.Api
dotnet run
```
API runs at https://localhost:5001
Swagger UI: https://localhost:5001/swagger

### Run with Docker
```powershell
docker-compose up
```

### Run Tests
```powershell
dotnet test
```

### Architecture Notes
- Domain: pure C# entities, no framework dependencies
- Application: business logic, interfaces, DTOs — no EF or Azure dependencies
- Infrastructure: EF Core, stub blob storage, stub notifications
- Api: thin HTTP layer — no business logic

### What's Stubbed
- Authentication: JWT stub middleware (any bearer token accepted in dev)
- Document Storage: local disk stub (IDocumentStorageService)
- Notifications: console logger stub (INotificationService)
- In production: replace stubs with Azure Blob Storage and Azure Communication Services
```

---

## 4. Submission Checklist

Before panel discussion, ensure all of the following are ready:

| Item | Format | Status |
|---|---|---|
| Solution Approach Document (Q1) | .docx (from template) / .pdf | DONE (convert MD to Word) |
| Estimation Sheet (Q2) | .xlsx | PENDING (fill Excel template) |
| DAR Document (Q3) | .docx (from template) / .pdf | DONE (convert MD to Word) |
| POC Source Code (Q4) | .zip (solution cleaned — no bin/obj) | PENDING |
| Architecture Diagrams (for Q1) | .vsdx (Visio source) + .png embeds | PENDING |
| README for POC | .md in zip | PENDING |

### Packaging the POC Zip
```powershell
# Clean the solution first
dotnet clean
# Remove bin and obj folders
Get-ChildItem -Recurse -Directory -Include "bin","obj" | Remove-Item -Recurse -Force
# Zip
Compress-Archive -Path .\eClaims -DestinationPath eClaims-POC.zip
```

---

## 5. Panel Discussion Prep

The panel will likely probe these areas — prepare answers:

| Topic | Likely Question | Prepared Answer Hint |
|---|---|---|
| Architecture choice | Why microservices over monolith? | Independent scalability; bounded contexts; team ownership — documented in ADR-001 in HLD |
| Database choice | Why SQL over NoSQL for claims? | ACID transactions; audit trail; regulatory compliance — ADR-004 in HLD |
| Auth choice | Why JWT over sessions? | Stateless; works across microservices without shared session store — ADR-005 in HLD |
| Saga pattern | How do you handle distributed transactions? | Choreography via Service Bus; each service reacts to events — ADR-002 in HLD |
| NFR | How do you achieve 99.9% availability? | AKS multi-zone; pod health probes; circuit breaker (Polly) — Section 6 in HLD |
| Estimation | Why 980 PDs? | Walk through phase breakdown; 14-month timeline; 12-person team |
| DAR | Why Azure Blob over SharePoint for DMS? | Cost at scale; native .NET SDK; no per-user licensing — Section 5 in DAR |
| POC | Why clean architecture? | Testability; each layer independently changeable; infrastructure swappable |
| Fraud | How would you add ML fraud detection? | Azure ML inference endpoint behind IFraudScoringService interface; plug in without changing orchestration |
| Scaling | How would you scale to 200M customers? | HPA on AKS; per-service DB; read replicas for reporting; Redis cache; CDN |
