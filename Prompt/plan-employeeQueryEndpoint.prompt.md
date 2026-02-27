# Plan: Employee Query Endpoint (Top 2 Rows)

**TL;DR** — Add a `GET /api/database/employees` endpoint to the existing `DatabaseController` that returns the top 2 rows from the `Employees` table in Azure SQL. This requires creating an `Employee` entity model, adding a `DbSet<Employee>` to `AppDbContext`, adding an `IEmployeeRepository` with its implementation, and registering it in DI. `Employees` table already exists in `sqldb-pima-dev` with sample data (10 rows)

---

## Steps

### Part A — Code Changes

1. **Create `Models/Employee.cs`** — Add an `Employee` entity class with properties matching the table columns (`EmployeeId`, `FirstName`, `LastName`, `Email`, `Phone`, `Department`, `JobTitle`, `HireDate`, `Salary`, `IsActive`, `CreatedAt`, `UpdatedAt`). Use `[Table("Employees")]` attribute to map to the existing table.

2. **Update `Data/AppDbContext.cs`** — Add `DbSet<Employee> Employees` property so EF Core knows about the table.

3. **Create `Repositories/IEmployeeRepository.cs`** — Interface with a single method: `Task<List<Employee>> GetTopAsync(int count)`.

4. **Create `Repositories/EmployeeRepository.cs`** — Implementation that injects `AppDbContext` and uses `Employees.Take(count).ToListAsync()` to return the top rows.

5. **Update `Controllers/DatabaseController.cs`** — Inject `IEmployeeRepository` alongside the existing `IDatabaseHealthRepository`. Add a new `GET api/database/employees` action that calls `GetTopAsync(2)` and returns the results.

6. **Update `Program.cs`** — Register `AddScoped<IEmployeeRepository, EmployeeRepository>()` in the DI container.

### Part B — Local Testing

7. **Build the project** — Run `dotnet build` and confirm zero errors.

8. **Kill any stale processes** — Free port 5166 if occupied: `Get-NetTCPConnection -LocalPort 5166 | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }`.

9. **Run locally** — `dotnet run` from the `Pima.Api` directory. Open `http://localhost:5166/swagger`.

10. **Test the new endpoint** — Swagger "Try it out" → `GET /api/database/employees` → expect 200 with 2 employee JSON objects.

11. **Verify existing endpoints still work** — `GET /api/database/health` → Healthy, `GET /api/secrets/MyTestSecret` → `HelloFromKeyVault`.

---

### Part C — Deploy to App Service

12. **Publish** — `dotnet publish -c Release -o ./publish`

13. **Package** — `Compress-Archive -Path ./publish/* -DestinationPath ./deploy.zip -Force`

14. **Deploy** — `az webapp deploy --name app-pima-dev --resource-group wordpressdevsal --src-path deploy.zip --type zip`

15. **Verify in Azure** — `curl https://app-pima-dev.azurewebsites.net/api/database/employees` → 200 with 2 employee objects.

---

## Verification

| Check | Method |
|-------|--------|
| Project builds | `dotnet build` — no errors |
| Swagger loads locally | Browse `http://localhost:5166/swagger` |
| Endpoint returns 2 rows locally | Swagger → `GET /api/database/employees` → 200 with 2 employee objects |
| Health endpoint still works locally | `GET /api/database/health` → Healthy |
| Secrets endpoint still works locally | `GET /api/secrets/MyTestSecret` → `HelloFromKeyVault` |
| Endpoint returns 2 rows in Azure | `curl https://app-pima-dev.azurewebsites.net/api/database/employees` → 200 |

---

## Decisions

- **Existing `DatabaseController`** over new `EmployeesController` — per user preference, keeps database-related endpoints together
- **Repository Pattern** — consistent with existing `IDatabaseHealthRepository` pattern
- **No new NuGet packages** — EF Core SqlServer is already installed
- **`[Table("Employees")]` attribute** — maps to the existing table without EF migrations
