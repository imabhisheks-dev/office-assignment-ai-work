# eClaims — Electronic Claims Processing Platform
**POC | .NET 8 | Clean Architecture | YCompany Promotion Assignment**

---

## Architecture Overview

```
eClaims.Api          HTTP entry point — controllers, middleware, DI wiring
eClaims.Application  Business logic — services, interfaces, DTOs
eClaims.Domain       Core entities, enums, exceptions (zero dependencies)
eClaims.Infrastructure  EF Core, repository, stub external services
```

**Dependency rule:** Domain <- Application <- Infrastructure <- Api  
No outer layer is ever referenced by an inner layer.

---

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Docker Desktop (optional — for SQL Server; InMemory DB used by default)

---

## Run (InMemory database — no setup required)

```powershell
cd src/eClaims.Api
dotnet run
```

- API: `https://localhost:5001`
- Swagger UI: `https://localhost:5001/swagger`

---

## Run Tests

```powershell
dotnet test
```

---

## Key API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/v1/claims` | Submit a new claim (FNOL) |
| GET | `/api/v1/claims/{claimId}` | Get claim by ID |
| GET | `/api/v1/claims?page=1&pageSize=10` | List claims (paginated) |
| POST | `/api/v1/claims/{claimId}/documents` | Upload supporting document |
| POST | `/api/v1/claims/{claimId}/adjudication` | Adjudicate a claim |

---

## What Is Stubbed (Production Replacements)

| Stub | Interface | Production Replacement |
|------|-----------|----------------------|
| `StubDocumentStorageService` | `IDocumentStorageService` | Azure Blob Storage |
| `ConsoleNotificationService` | `INotificationService` | Azure Communication Services |
| InMemory EF database | `EClaimsDbContext` | Azure SQL Server |
| Hardcoded `customerId` | JWT claims | Azure AD B2C JWT Bearer |

Swap any stub by updating `Infrastructure/DependencyInjection.cs` — Application and Domain layers are untouched.

---

## Package Before Submission

```powershell
dotnet clean
Get-ChildItem -Recurse -Directory -Include "bin","obj" | Remove-Item -Recurse -Force
Compress-Archive -Path . -DestinationPath eClaims-POC.zip
```
