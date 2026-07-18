# eClaims POC — Architecture and Dry-Run Walkthrough
**YCompany | Promotion Assignment | Senior Staff Engineer (3.3-DOTNET-WEB)**

> This document explains how the solution works layer by layer, traces each API flow
> end-to-end, and shows sample requests and responses — without needing to build or run it.

---

## 1. Solution Structure at a Glance

```
eClaims/
+-- src/
|   +-- eClaims.Domain/            Zero external dependencies — pure C# models
|   +-- eClaims.Application/       Business logic, interfaces, DTOs
|   +-- eClaims.Infrastructure/    EF Core (InMemory), stub services
|   +-- eClaims.Api/               ASP.NET Core Web API — thin HTTP layer
+-- tests/
|   +-- eClaims.UnitTests/         xUnit + Moq — tests for services
+-- docker-compose.yml
+-- README.md
```

### Dependency Rule (Clean Architecture)
```
eClaims.Api
    └── eClaims.Infrastructure
            └── eClaims.Application
                    └── eClaims.Domain
```
**Inner layers never reference outer layers.**  
Domain has zero NuGet dependencies. Application knows nothing about EF Core or Azure.

---

## 2. Layer-by-Layer Explanation

### 2.1 Domain Layer — `eClaims.Domain`

Pure C# models with no framework references. This layer would be identical whether the app runs on Azure, AWS, or on-premise.

| File | What It Does |
|---|---|
| `Entities/Claim.cs` | The core aggregate. Factory method `Claim.Create(...)` enforces invariants on construction. `ApproveWithAmount()` and `Reject()` encapsulate status transitions. |
| `Entities/ClaimDocument.cs` | Metadata for uploaded documents. Actual binary goes to blob storage (stub in POC). |
| `Enums/ClaimStatus.cs` | `Draft -> Submitted -> UnderReview -> Adjudicated -> Settled / Rejected` |
| `Enums/ClaimType.cs` | `AutoDamage`, `Theft`, `TotalLoss`, `Windscreen` |
| `Exceptions/ClaimNotFoundException.cs` | Typed exception — caught by middleware, mapped to HTTP 404. |

**Key design:** `Claim` uses a private setter + private constructor pattern. External code calls named methods (`ApproveWithAmount`, `Reject`) — never sets `Status = ...` directly. This prevents invalid state transitions.

---

### 2.2 Application Layer — `eClaims.Application`

Contains all business logic. Depends only on Domain. Defines interfaces that Infrastructure must implement.

#### Interfaces (contracts, not implementations)

| Interface | Purpose | Implemented By |
|---|---|---|
| `IClaimsRepository` | Persist and retrieve claims | `ClaimsRepository` (EF Core) |
| `IDocumentStorageService` | Upload document binaries | `StubDocumentStorageService` (local stub) |
| `INotificationService` | Send email/SMS alerts | `ConsoleNotificationService` (logger stub) |

> **Why interfaces?** The Application layer is independently unit-testable — tests inject mocks.
> Swapping Azure Blob Storage in production requires only changing `DependencyInjection.cs` in Infrastructure.

#### Services

**`ClaimsService`** — the core business orchestrator:
```
SubmitClaimAsync(customerId, request)
  1. Parse and validate ClaimType enum
  2. Call Claim.Create(...) — domain factory
  3. Persist via IClaimsRepository.AddAsync()
  4. Notify customer via INotificationService.SendAsync()
  5. Return ClaimDto

GetClaimAsync(claimId)
  1. Load from repository
  2. Throw ClaimNotFoundException if not found (-> HTTP 404 via middleware)
  3. Return ClaimDto

ListClaimsAsync(customerId, page, pageSize)
  1. Paginated query via repository
  2. Return PagedResult<ClaimDto> with total count

UploadDocumentAsync(claimId, userId, docType, stream, fileName, contentType)
  1. Load claim (or throw 404)
  2. Upload binary via IDocumentStorageService.UploadAsync()
  3. Create ClaimDocument entity with returned storage URI
  4. Persist document metadata via repository
```

**`AdjudicationService`** — approve or reject a claim:
```
AdjudicateAsync(claimId, request)
  1. Load claim (or throw 404)
  2. If Approved:
       - Require ApprovedAmount (or throw 422)
       - Call claim.ApproveWithAmount(amount)
       - Notify customer of approval
  3. If Rejected:
       - Require RejectionReason (or throw 422)
       - Call claim.Reject(reason)
       - Notify customer of rejection
  4. Persist updated claim
  5. Return ClaimDto with new status
```

---

### 2.3 Infrastructure Layer — `eClaims.Infrastructure`

Implements the interfaces defined in Application. Controllers never reference this layer directly.

#### `EClaimsDbContext` (EF Core)
- Configured with InMemory provider for POC (no SQL Server install needed)
- Swap to `UseSqlServer(connectionString)` in `DependencyInjection.cs` for production
- Fluent API defines indexes on `CustomerId` and `Status` — demonstrates DB design thinking

#### `ClaimsRepository`
- Implements `IClaimsRepository` using EF Core LINQ
- `GetByCustomerAsync` uses `Skip/Take` for pagination
- `Include(c => c.Documents)` eager-loads related documents on `GetByIdAsync`

#### Stubs (swap for production)

| Stub | Comment in Code | Production Swap |
|---|---|---|
| `StubDocumentStorageService` | Returns `local://stubs/...` URI | Replace with `Azure.Storage.Blobs` |
| `ConsoleNotificationService` | Logs to `ILogger` | Replace with `Azure.Communication.Email` |

**No code changes in Application or Domain are needed for these swaps** — only `DependencyInjection.cs`.

#### `DependencyInjection.cs`
```csharp
services.AddDbContext<EClaimsDbContext>(opt => opt.UseInMemoryDatabase("eClaims"));
services.AddScoped<IClaimsRepository, ClaimsRepository>();
services.AddScoped<IDocumentStorageService, StubDocumentStorageService>();   // swap here
services.AddScoped<INotificationService, ConsoleNotificationService>();       // swap here
```

---

### 2.4 API Layer — `eClaims.Api`

Thin HTTP boundary layer. Controllers only: receive request, call service, return response.
**Zero business logic in controllers.**

#### `Program.cs` — Startup Wiring
```
builder.Services.AddApplicationServices()      // registers ClaimsService, AdjudicationService
builder.Services.AddInfrastructureServices()   // registers DbContext, Repository, Stubs
builder.Services.AddControllers()
builder.Services.AddSwaggerGen()

app.UseMiddleware<ExceptionHandlingMiddleware>()  // must be first — wraps everything
app.UseSwagger()
app.MapControllers()
```

#### `ExceptionHandlingMiddleware`
Maps typed domain exceptions to HTTP status codes — controllers stay clean:

| Exception | HTTP Status |
|---|---|
| `ClaimNotFoundException` | `404 Not Found` |
| `ArgumentException` | `422 Unprocessable Entity` |
| Any other `Exception` | `500 Internal Server Error` (no details exposed to client) |

---

## 3. API Endpoints — Dry-Run Flows

### 3.1 Submit a Claim (FNOL)

**Request:**
```http
POST /api/v1/claims
Content-Type: application/json

{
  "policyId": "a1b2c3d4-0000-0000-0000-000000000001",
  "claimType": "AutoDamage",
  "incidentDescription": "Vehicle hit a pothole on Highway 101. Front right tyre and rim damaged.",
  "incidentDate": "2026-07-15T10:30:00Z",
  "claimedAmount": 1500.00
}
```

**What happens (trace through layers):**
```
ClaimsController.SubmitClaim(request)
  -> customerId = GetCurrentUserId()          // stub: fixed Guid in POC; JWT in prod
  -> claimsService.SubmitClaimAsync(...)
       -> Enum.TryParse("AutoDamage")          // validates ClaimType
       -> Claim.Create(policyId, customerId, AutoDamage, desc, date, 1500)
            // ClaimId = new Guid, ClaimNumber = "ECL-2026-A3F9C2", Status = Submitted
       -> repository.AddAsync(claim)           // saved to InMemory DB
       -> notifications.SendAsync(customerId, "Claim Received", "Your claim ECL-2026-A3F9C2...")
            // console logs: [NOTIFICATION] To: 00000000... | Subject: Claim Received
       -> return ClaimDto
  -> return HTTP 201 Created
       Location: /api/v1/claims/ecf1a2b3-...
```

**Response:**
```http
HTTP/1.1 201 Created
Location: /api/v1/claims/ecf1a2b3-0000-0000-0000-000000000099

{
  "claimId": "ecf1a2b3-0000-0000-0000-000000000099",
  "claimNumber": "ECL-2026-A3F9C2",
  "policyId": "a1b2c3d4-0000-0000-0000-000000000001",
  "customerId": "00000000-0000-0000-0000-000000000001",
  "claimType": "AutoDamage",
  "status": "Submitted",
  "incidentDescription": "Vehicle hit a pothole on Highway 101...",
  "incidentDate": "2026-07-15T10:30:00Z",
  "claimedAmount": 1500.00,
  "approvedAmount": null,
  "rejectionReason": null,
  "submittedAt": "2026-07-18T11:45:00Z"
}
```

---

### 3.2 Get Claim Status

**Request:**
```http
GET /api/v1/claims/ecf1a2b3-0000-0000-0000-000000000099
```

**Trace:**
```
ClaimsController.GetClaim(claimId)
  -> claimsService.GetClaimAsync(claimId)
       -> repository.GetByIdAsync(claimId)     // EF Core: SELECT * FROM Claims WHERE ClaimId = ?
       -> if null: throw ClaimNotFoundException("ecf1a2b3...")
            -> ExceptionHandlingMiddleware catches -> HTTP 404
       -> return ClaimDto
  -> return HTTP 200 OK
```

---

### 3.3 List Claims (Paginated)

**Request:**
```http
GET /api/v1/claims?page=1&pageSize=10
```

**Trace:**
```
ClaimsController.ListClaims(page=1, pageSize=10)
  -> claimsService.ListClaimsAsync(customerId, 1, 10)
       -> repository.GetByCustomerAsync(...)
            // EF: WHERE CustomerId = ? ORDER BY SubmittedAt DESC SKIP 0 TAKE 10
       -> repository.CountByCustomerAsync(...)
            // EF: SELECT COUNT(*) WHERE CustomerId = ?
       -> return PagedResult<ClaimDto>
  -> return HTTP 200 OK
```

**Response:**
```json
{
  "items": [ { "claimId": "...", "claimNumber": "ECL-2026-A3F9C2", "status": "Submitted", ... } ],
  "total": 1,
  "page": 1,
  "pageSize": 10
}
```

---

### 3.4 Adjudicate a Claim (Approve)

**Request:**
```http
POST /api/v1/claims/ecf1a2b3-0000-0000-0000-000000000099/adjudication
Content-Type: application/json

{
  "approved": true,
  "approvedAmount": 1350.00
}
```

**Trace:**
```
AdjudicationController.Adjudicate(claimId, request)
  // [Authorize(Roles = "Adjuster")] would enforce role in production
  -> adjudicationService.AdjudicateAsync(claimId, request)
       -> repository.GetByIdAsync(claimId)
       -> request.Approved == true
            -> request.ApprovedAmount == null ? throw ArgumentException -> HTTP 422
            -> claim.ApproveWithAmount(1350.00)
                 // claim.Status = Adjudicated, claim.ApprovedAmount = 1350.00
            -> notifications.SendAsync(customerId, "Claim Approved", "...approved for $1,350.00")
       -> repository.UpdateAsync(claim)
       -> return ClaimDto
  -> return HTTP 200 OK, status = "Adjudicated", approvedAmount = 1350.00
```

---

### 3.5 Adjudicate a Claim (Reject)

**Request:**
```http
POST /api/v1/claims/ecf1a2b3-0000-0000-0000-000000000099/adjudication

{
  "approved": false,
  "rejectionReason": "Claim filed after policy expiry (Policy clause 4.2)"
}
```

**Response:**
```json
{
  "status": "Rejected",
  "rejectionReason": "Claim filed after policy expiry (Policy clause 4.2)",
  "approvedAmount": null
}
```

---

### 3.6 Upload a Document

**Request:**
```http
POST /api/v1/claims/ecf1a2b3-0000-0000-0000-000000000099/documents?documentType=PoliceReport
Content-Type: multipart/form-data

[binary file: police-report.pdf]
```

**Trace:**
```
ClaimsController.UploadDocument(claimId, file, documentType)
  -> claimsService.UploadDocumentAsync(claimId, userId, "PoliceReport", stream, "police-report.pdf", "application/pdf")
       -> repository.GetByIdAsync(claimId)       // verify claim exists
       -> storage.UploadAsync(stream, fileName, contentType)
            // StubDocumentStorageService returns: "local://stubs/documents/{guid}/police-report.pdf"
            // Production: Azure Blob Storage returns SAS URL
       -> ClaimDocument.Create(claimId, "PoliceReport", "police-report.pdf", uri, ...)
       -> repository.AddDocumentAsync(doc)
       -> return ClaimDto
  -> return HTTP 201 Created
```

---

## 4. Unit Tests — What They Verify

Tests live in `tests/eClaims.UnitTests/`. They use **Moq** to inject mock interfaces — no database, no HTTP, no Azure.

### `ClaimsServiceTests`

| Test | Verifies |
|---|---|
| `SubmitClaim_ValidRequest_ReturnsDtoWithSubmittedStatus` | Service calls repository.AddAsync, notification sent, status = Submitted |
| `GetClaim_ExistingId_ReturnsDto` | Service maps entity to DTO correctly |
| `GetClaim_NonExistentId_ThrowsClaimNotFoundException` | 404 path — null from repo raises typed exception |
| `SubmitClaim_InvalidClaimType_ThrowsArgumentException` | Invalid enum string raises ArgumentException |

### `AdjudicationServiceTests`

| Test | Verifies |
|---|---|
| `Adjudicate_Approve_SetsAdjudicatedStatus` | Approval sets status, sets ApprovedAmount |
| `Adjudicate_Reject_SetsRejectedStatus` | Rejection sets status, sets RejectionReason |
| `Adjudicate_ApproveWithoutAmount_ThrowsArgumentException` | Business rule: amount required on approval |

**Test pattern used:**
```
Arrange: mock repository returns a known Claim
Act:     call service method
Assert:  verify return DTO + verify mock interactions (Verify repository.UpdateAsync called once)
```

---

## 5. Production Readiness — What's Stubbed and How to Swap

| What Is Stubbed | File | Production Replacement | Swap Location |
|---|---|---|---|
| Document storage (local URI) | `StubDocumentStorageService.cs` | `Azure.Storage.Blobs.BlobContainerClient` | `Infrastructure/DependencyInjection.cs` |
| Notifications (console log) | `ConsoleNotificationService.cs` | `Azure.Communication.Email` / Twilio | `Infrastructure/DependencyInjection.cs` |
| Database (InMemory EF) | `Infrastructure/DependencyInjection.cs` | `opt.UseSqlServer(connectionString)` | `Infrastructure/DependencyInjection.cs` |
| Authentication (hardcoded userId) | `ClaimsController.GetCurrentUserId()` | `HttpContext.User.FindFirst(ClaimTypes.NameIdentifier)` | `ClaimsController.cs` |
| Authorization (commented out) | `Program.cs` | `app.UseAuthentication(); app.UseAuthorization()` | `Program.cs` |

**In every case, only Infrastructure or the thin API layer changes. Application and Domain are untouched.**

---

## 6. How to Run (When Build Is Ready)

```powershell
# Navigate to API project
cd c:\as7\repo\promo-work\eClaims\src\eClaims.Api

# Run (InMemory DB — no setup needed)
dotnet run

# Swagger UI opens at:
# https://localhost:5001/swagger

# Run all unit tests
dotnet test c:\as7\repo\promo-work\eClaims\eClaims.slnx
```

### Quick Smoke Test (curl / Swagger)
```powershell
# 1. Submit a claim
$body = '{"policyId":"a1b2c3d4-0000-0000-0000-000000000001","claimType":"AutoDamage","incidentDescription":"Front tyre damaged","incidentDate":"2026-07-15T10:00:00Z","claimedAmount":1500}'
Invoke-RestMethod -Method Post -Uri "https://localhost:5001/api/v1/claims" -Body $body -ContentType "application/json" -SkipCertificateCheck

# 2. Get the returned claimId from response, then retrieve it
Invoke-RestMethod -Uri "https://localhost:5001/api/v1/claims/{claimId}" -SkipCertificateCheck

# 3. Adjudicate
$adj = '{"approved":true,"approvedAmount":1350}'
Invoke-RestMethod -Method Post -Uri "https://localhost:5001/api/v1/claims/{claimId}/adjudication" -Body $adj -ContentType "application/json" -SkipCertificateCheck
```

---

## 7. Architecture Decisions Demonstrated in the Code

| Decision | Where Visible in Code | Why |
|---|---|---|
| Clean Architecture layers | Project references — `Domain` has no references in; `Api` references all | Inner layers stay independent of frameworks |
| Factory method on entity | `Claim.Create(...)` in `Domain/Entities/Claim.cs` | Enforces construction invariants; no invalid state |
| Interface-driven external dependencies | `IDocumentStorageService`, `INotificationService` in Application | Enables stub -> real swap without touching business logic |
| Exception-to-HTTP mapping in middleware | `Middleware/ExceptionHandlingMiddleware.cs` | Controllers stay clean; consistent error response shape |
| Pagination on all list endpoints | `ListClaimsAsync(page, pageSize)` + `Skip/Take` in repository | Prevents unbounded queries; performance-safe |
| Per-service DI extension methods | `Application/DependencyInjection.cs`, `Infrastructure/DependencyInjection.cs` | `Program.cs` stays clean; layers encapsulate their own wiring |
| `public partial class Program` | End of `Program.cs` | Allows `WebApplicationFactory<Program>` in integration tests |
