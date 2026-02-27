# Plan: C# REST API with Azure Key Vault & Managed Identity

**TL;DR** — Scaffold a .NET 9 controller-based REST API with a single GET endpoint that retrieves a secret from Azure Key Vault. Swagger UI (Swashbuckle) is used for testing. Azure infrastructure (App Service + Key Vault) is provisioned via Azure CLI with system-assigned managed identity and RBAC-based access. `DefaultAzureCredential` ensures the same code works locally (via Azure CLI login) and in Azure (via managed identity).

---

## Steps

### Part A — Project Scaffolding

1. **Create the solution & project** — Run `dotnet new webapi -n Pima.Api --use-controllers -f net9.0` inside `c:\workspace\Delivery\Pima`. This generates a controller-based Web API targeting .NET 9 with default Swagger support.

2. **Add NuGet packages** — Install these three packages in the `Pima.Api` project:
   - `Azure.Identity` — provides `DefaultAzureCredential`
   - `Azure.Security.KeyVault.Secrets` — Key Vault Secrets client
   - `Azure.Extensions.AspNetCore.Configuration.Secrets` — integrates Key Vault into `IConfiguration` (optional, for config-based approach)

3. **Configure Key Vault URI in settings** — Add a `KeyVault:VaultUri` entry in `appsettings.json` (e.g., `"https://<your-vault-name>.vault.azure.net/"`). Use `appsettings.Development.json` for local dev overrides.

4. **Register Key Vault services in `Program.cs`** — Add `SecretClient` to DI using `DefaultAzureCredential` and the vault URI from configuration. Keep Swagger middleware (`UseSwagger` / `UseSwaggerUI`) enabled for all environments (or at minimum Development).

5. **Create `SecretsController`** — Add a new controller under `Controllers/SecretsController.cs`:
   - Route: `api/secrets`
   - Single GET endpoint: `GET api/secrets/{secretName}`
   - Inject `SecretClient`, call `GetSecretAsync(secretName)`, return the secret value in a JSON response
   - Add proper error handling (404 if secret not found, 500 for other failures)
   - Add XML doc comments and `[ProducesResponseType]` attributes for Swagger documentation

6. **Remove the default `WeatherForecast` controller** — Clean up the template scaffolding (delete `WeatherForecastController.cs` and the `WeatherForecast.cs` model).

---

### Part B — Local Testing

7. **Sign in to Azure locally** — Run `az login` so `DefaultAzureCredential` can authenticate using your Azure CLI session.

8. **Run the API locally** — `dotnet run` from the project directory. Open `https://localhost:<port>/swagger` to access Swagger UI.

9. **Test the GET endpoint** — Use Swagger UI's "Try it out" to call `GET /api/secrets/{secretName}` with a valid secret name from your Key Vault.

---

### Part C — Azure Infrastructure Setup (Azure CLI)

10. **Set shell variables** — Define reusable variables: location, App Service plan name, App Service name, Key Vault name. Resource group is `wordpressdevsal` (already exists).

11. **Create Key Vault** — `az keyvault create --name <kv-name> --resource-group wordpressdevsal --location <location> --enable-rbac-authorization true` (RBAC mode, not access policies).

12. **Add a test secret to Key Vault** — `az keyvault secret set --vault-name <kv-name> --name "MyTestSecret" --value "HelloFromKeyVault"`

13. **Grant yourself Key Vault Secrets Officer role** — `az role assignment create --role "Key Vault Secrets Officer" --assignee <your-user-object-id> --scope /subscriptions/<sub-id>/resourceGroups/wordpressdevsal/providers/Microsoft.KeyVault/vaults/<kv-name>` — needed for local dev and managing secrets.

14. **Create App Service Plan** — `az appservice plan create --name <plan-name> --resource-group wordpressdevsal --sku B1 --is-linux` (Linux, Basic tier).

15. **Create App Service** — `az webapp create --name <app-name> --resource-group wordpressdevsal --plan <plan-name> --runtime "DOTNETCORE:9.0"`

16. **Enable system-assigned Managed Identity** — `az webapp identity assign --name <app-name> --resource-group wordpressdevsal`. Note the `principalId` from the output.

17. **Grant the App Service identity Key Vault Secrets User role** — `az role assignment create --role "Key Vault Secrets User" --assignee <principalId> --scope /subscriptions/<sub-id>/resourceGroups/wordpressdevsal/providers/Microsoft.KeyVault/vaults/<kv-name>`

18. **Set App Service configuration** — `az webapp config appsettings set --name <app-name> --resource-group wordpressdevsal --settings KeyVault__VaultUri=https://<kv-name>.vault.azure.net/` (double underscore maps to `:` in .NET config).

---

### Part D — Deploy & Verify

19. **Publish the app** — `dotnet publish -c Release -o ./publish` then `cd publish && zip -r ../deploy.zip .`

20. **Deploy to App Service** — `az webapp deploy --name <app-name> --resource-group wordpressdevsal --src-path deploy.zip --type zip`

21. **Verify via Swagger** — Navigate to `https://<app-name>.azurewebsites.net/swagger` and test the GET endpoint with `MyTestSecret`.

---

## Verification

| Check | Method |
|-------|--------|
| API builds | `dotnet build` — no errors |
| Swagger loads locally | Browse `https://localhost:<port>/swagger` |
| GET endpoint works locally | Swagger "Try it out" → 200 with secret value |
| Managed identity is assigned | `az webapp identity show --name <app-name> --resource-group wordpressdevsal` returns a `principalId` |
| RBAC role assigned | `az role assignment list --scope <kv-resource-id>` shows `Key Vault Secrets User` for the App Service identity |
| Swagger loads in Azure | Browse `https://<app-name>.azurewebsites.net/swagger` |
| GET endpoint works in Azure | Swagger "Try it out" → 200 with `HelloFromKeyVault` |

---

## Decisions

- **Controller-based API** over Minimal APIs — per user preference
- **Swashbuckle** for Swagger UI — per user preference, classic and widely supported
- **Azure CLI** for infrastructure — simplest for PoC; Bicep can be added later for repeatability
- **System-assigned managed identity** over user-assigned — simpler lifecycle, 1:1 with the App Service
- **RBAC authorization** on Key Vault — modern best practice over access policies
- **`DefaultAzureCredential`** — single auth code path for both local dev (Azure CLI) and Azure (managed identity)
- **`Key Vault Secrets User`** role for App Service (read-only), **`Key Vault Secrets Officer`** for developer (read/write)
