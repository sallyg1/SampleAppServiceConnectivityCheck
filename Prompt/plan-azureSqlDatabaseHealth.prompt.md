# Plan: Azure SQL Database Health-Check Endpoint (EF Core + Repository Pattern)

**TL;DR** — Expand the existing Pima.Api (.NET 10, controller-based) with a new `GET /api/database/health` endpoint that validates connectivity to an Azure SQL Database. Uses Entity Framework Core with the Repository Pattern. Azure SQL is provisioned via Azure CLI with passwordless auth (managed identity + `Active Directory Default`). The same `DefaultAzureCredential` strategy already in place for Key Vault is reused for SQL access.

---

## Prerequisites (already done)

- Pima.Api project targeting **net10.0**, deployed to `app-pima-dev` in resource group `wordpressdevsal` (centralus)
- System-assigned managed identity enabled (principalId: `601a819e-c77b-4dfa-9cdf-5b666919e1e9`)
- `DefaultAzureCredential` already wired for Key Vault access
- Subscription: `56eb2789-39c1-4ebb-b607-8cada47c0514`

---

## Steps

### Part A — Code Changes

1. **Add EF Core NuGet package** — Run `dotnet add package Microsoft.EntityFrameworkCore.SqlServer` in the `Pima.Api` project directory.

2. **Create `Data/AppDbContext.cs`** — A minimal `DbContext` subclass (no entity sets needed). Its only purpose is to provide `Database.CanConnectAsync()` for the health check.

3. **Create `Repositories/IDatabaseHealthRepository.cs`** — Interface with a single method: `Task<bool> CanConnectAsync()`.

4. **Create `Repositories/DatabaseHealthRepository.cs`** — Implementation that injects `AppDbContext` and delegates to `context.Database.CanConnectAsync()`. Catches `Exception` and returns `false` on failure.

5. **Create `Controllers/DatabaseController.cs`** — New controller:
   - Route: `api/database`
   - `GET api/database/health` — injects `IDatabaseHealthRepository`, calls `CanConnectAsync()`
   - Returns `DatabaseHealthResponse` model (defined in the same file) with `Status` ("Healthy" / "Unhealthy"), `Database` (catalog name from connection string), and `CheckedAt` (UTC timestamp)
   - HTTP 200 for healthy, 503 (Service Unavailable) for unhealthy
   - `[ProducesResponseType]` attributes and XML doc comments for Swagger

6. **Update `Program.cs`** — Register EF Core and the repository in DI:
   ```csharp
   builder.Services.AddDbContext<AppDbContext>(options =>
       options.UseSqlServer(builder.Configuration.GetConnectionString("SqlDatabase")));
   builder.Services.AddScoped<IDatabaseHealthRepository, DatabaseHealthRepository>();
   ```

7. **Update `appsettings.json`** — Add the connection string section:
   ```json
   "ConnectionStrings": {
     "SqlDatabase": "Server=tcp:sql-pima-dev.database.windows.net,1433;Database=sqldb-pima-dev;Authentication=Active Directory Default;Encrypt=True;TrustServerCertificate=False;"
   }
   ```

---

### Part B — Local Testing

8. **Build the project** — `dotnet build` — confirm zero errors.

9. **Run locally & test** — `dotnet run`, open Swagger UI, call `GET /api/database/health`. Expect `Unhealthy` if Azure SQL hasn't been provisioned yet, or `Healthy` once the database exists and your Azure CLI identity has access.

---

### Part C — Azure SQL Infrastructure (Azure CLI)

10. **Create Azure SQL Server** —
    ```bash
    az sql server create \
      --name sql-pima-dev \
      --resource-group wordpressdevsal \
      --location centralus \
      --enable-ad-only-auth \
      --external-admin-principal-type User \
      --external-admin-name "admin@MngEnvMCAP204754.onmicrosoft.com" \
      --external-admin-sid b4d4e2a1-4e0d-4494-a9a0-b41d4cdd3732
    ```
    This creates an Entra ID-only SQL Server (no SQL auth passwords).

11. **Create Azure SQL Database** —
    ```bash
    az sql db create \
      --name sqldb-pima-dev \
      --server sql-pima-dev \
      --resource-group wordpressdevsal \
      --service-objective S0 \
      --backup-storage-redundancy Local
    ```

12. **Allow Azure services to connect** —
    ```bash
    az sql server firewall-rule create \
      --server sql-pima-dev \
      --resource-group wordpressdevsal \
      --name AllowAzureServices \
      --start-ip-address 0.0.0.0 \
      --end-ip-address 0.0.0.0
    ```

13. **Grant App Service managed identity database access** — Connect via `sqlcmd` or Azure Portal Query Editor and run:
    ```sql
    CREATE USER [app-pima-dev] FROM EXTERNAL PROVIDER;
    ALTER ROLE db_datareader ADD MEMBER [app-pima-dev];
    ALTER ROLE db_datawriter ADD MEMBER [app-pima-dev];
    ```

14. **Set the connection string on App Service** —
    ```bash
    az webapp config connection-string set \
      --name app-pima-dev \
      --resource-group wordpressdevsal \
      --connection-string-type SQLAzure \
      --settings SqlDatabase="Server=tcp:sql-pima-dev.database.windows.net,1433;Database=sqldb-pima-dev;Authentication=Active Directory Default;Encrypt=True;TrustServerCertificate=False;"
    ```

---

### Part D — Deploy & Verify

15. **Publish** — `dotnet publish -c Release -o ./publish`

16. **Package** — `Compress-Archive -Path ./publish/* -DestinationPath ./deploy.zip -Force`

17. **Deploy** — `az webapp deploy --name app-pima-dev --resource-group wordpressdevsal --src-path deploy.zip --type zip`

18. **Verify via Swagger** — Navigate to `https://app-pima-dev.azurewebsites.net/swagger` and call `GET /api/database/health`. Expect `{"status":"Healthy","database":"sqldb-pima-dev","checkedAt":"..."}`.

---

## Verification

| Check | Method |
|-------|--------|
| EF Core package installed | `Pima.Api.csproj` contains `Microsoft.EntityFrameworkCore.SqlServer` |
| Project builds | `dotnet build` — no errors |
| Health endpoint returns locally | Swagger → `GET /api/database/health` → 200 or 503 |
| SQL Server exists | `az sql server show --name sql-pima-dev --resource-group wordpressdevsal` |
| Database exists | `az sql db show --name sqldb-pima-dev --server sql-pima-dev --resource-group wordpressdevsal` |
| Managed identity has DB access | `SELECT name FROM sys.database_principals WHERE name = 'app-pima-dev'` |
| Health endpoint returns in Azure | `https://app-pima-dev.azurewebsites.net/api/database/health` → 200 Healthy |

---

## Decisions

- **EF Core** for database connectivity — aligns with .NET ecosystem; `Database.CanConnectAsync()` provides a clean health check without raw ADO.NET
- **Repository Pattern** — abstracts data access behind `IDatabaseHealthRepository`, making the controller testable with mocks
- **Minimal `DbContext`** — no entity sets defined; the context exists solely for connectivity validation (extend later for real entities)
- **`Authentication=Active Directory Default`** — passwordless; uses `DefaultAzureCredential` under the hood, consistent with Key Vault auth strategy
- **Entra ID-only SQL Server** — no SQL auth passwords to manage; modern best practice
- **S0 tier** — lowest standard tier, appropriate for PoC; scale up as needed
- **503 Service Unavailable** for unhealthy — semantically correct HTTP status for a downstream dependency failure
