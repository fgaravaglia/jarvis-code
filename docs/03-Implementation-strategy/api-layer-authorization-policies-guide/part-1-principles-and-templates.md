# Autorizzazione .NET - Principi e Template di Implementazione

## Principi Architetturali

### 1. Separazione delle Responsabilità
- **Policy**: definisce il "cosa" (nome simbolico della regola)
- **Requirement**: contratto dell'autorizzazione (interfaccia)
- **Handler**: logica di business del "come verificare"
- **Controller**: applica la policy tramite attributo `[Authorize]`

### 2. Regole di Composizione
- Una policy può combinare più requirement
- Un requirement può avere più handler (valutati in OR)
- Gli handler ricevono dipendenze via DI (repository, servizi, HttpContext)

### 3. Policy Parametriche vs Policy Statiche

**PROBLEMA CRITICO**: Rischio esplosione di policy identiche per ogni permesso.

#### ❌ ANTI-PATTERN: Policy per ogni permesso
```csharp
// SBAGLIATO: 50+ policy quasi identiche
options.AddPolicy("CanReadBoard", policy => 
    policy.RequireClaim("permission", "read:board"));
options.AddPolicy("CanWriteBoard", policy => 
    policy.RequireClaim("permission", "write:board"));
options.AddPolicy("CanDeleteBoard", policy => 
    policy.RequireClaim("permission", "delete:board"));
// ... codice ripetitivo insostenibile
```

#### ✅ SOLUZIONE: Policy Provider Dinamico

**Quando usare policy dinamiche:**
- Autorizzazioni basate su claim semplici (es. `permission:read:board`)
- Pattern ripetitivo su decine di endpoint
- Sistema di permessi configurabile (OAuth scopes, ACL)

**Quando usare policy statiche:**
- Logica multi-requirement (ruolo + claim + stato risorsa)
- Resource-based authorization (ownership, gerarchia)
- Regole di business complesse con handler custom

#### Decision Tree

```
Il permesso è solo verifica di un claim?
├─ SÌ → Policy Provider Dinamico (vedi Approccio A)
└─ NO → Dipende da cosa?
    ├─ Combinazione Ruolo + Claim → Policy statica composita
    ├─ Ownership risorsa → Custom Requirement + Handler (Approccio B)
    └─ Logica business (DB, API) → Custom Requirement + Handler
```

---

## Template di Implementazione

### OPZIONE 1: Policy Dinamiche (Permessi Semplici)

**Scenario**: Hai 20+ endpoint con permessi tipo `read:X`, `write:X`, `delete:X`.

#### Step 1: Authorization Policy Provider Custom

```csharp
// File: Authorization/PermissionPolicyProvider.cs
using Microsoft.AspNetCore.Authorization;
using Microsoft.Extensions.Options;

namespace YourApp.Authorization;

/// <summary>
/// Genera policy dinamicamente dal nome, evitando esplosione di policy statiche.
/// Supporta pattern: RequirePermission:{permissionName}
/// </summary>
public class PermissionPolicyProvider : IAuthorizationPolicyProvider
{
    private const string PermissionPrefix = "RequirePermission:";
    private readonly DefaultAuthorizationPolicyProvider _fallbackProvider;

    public PermissionPolicyProvider(IOptions<AuthorizationOptions> options)
    {
        // Fallback per policy statiche (es. custom requirement)
        _fallbackProvider = new DefaultAuthorizationPolicyProvider(options);
    }

    public Task<AuthorizationPolicy?> GetPolicyAsync(string policyName)
    {
        // Se policy inizia con prefix, generala dinamicamente
        if (policyName.StartsWith(PermissionPrefix, StringComparison.OrdinalIgnoreCase))
        {
            var permission = policyName.Substring(PermissionPrefix.Length);
            
            var policy = new AuthorizationPolicyBuilder()
                .RequireAuthenticatedUser()
                .RequireClaim("permission", permission)
                .Build();
            
            return Task.FromResult<AuthorizationPolicy?>(policy);
        }

        // Altrimenti usa policy statiche registrate
        return _fallbackProvider.GetPolicyAsync(policyName);
    }

    public Task<AuthorizationPolicy> GetDefaultPolicyAsync() => 
        _fallbackProvider.GetDefaultPolicyAsync();

    public Task<AuthorizationPolicy?> GetFallbackPolicyAsync() => 
        _fallbackProvider.GetFallbackPolicyAsync();
}
```

#### Step 2: Attributo Custom per Sintassi Pulita

```csharp
// File: Authorization/RequirePermissionAttribute.cs
using Microsoft.AspNetCore.Authorization;

namespace YourApp.Authorization;

/// <summary>
/// Verifica che l'utente abbia il claim 'permission' con valore specificato.
/// Usa: [RequirePermission("read:board")] invece di [Authorize(Policy = "...")]
/// </summary>
public class RequirePermissionAttribute : AuthorizeAttribute
{
    public RequirePermissionAttribute(string permission)
    {
        // Delega a PermissionPolicyProvider tramite naming convention
        Policy = $"RequirePermission:{permission}";
    }
}
```

#### Step 3: Registrazione (Program.cs)

```csharp
// IMPORTANTE: registra PRIMA di AddControllers()
builder.Services.AddSingleton<IAuthorizationPolicyProvider, PermissionPolicyProvider>();

builder.Services.AddAuthorization(options =>
{
    // Qui registri SOLO policy statiche complesse
    options.AddPolicy("CanApproveDeal", policy =>
    {
        policy.RequireClaim("permission", "approve:deal");
        policy.RequireClaim("seniority", "Senior", "Lead");
        policy.Requirements.Add(new DealAmountLimitRequirement(1_000_000));
    });
});
```

#### Step 4: Uso nei Controller

```csharp
[ApiController]
[Route("api/boards")]
public class BoardsController : ControllerBase
{
    // Policy generata dinamicamente - zero configurazione
    [HttpGet("{id}")]
    [RequirePermission("read:board")]
    public IActionResult GetBoard(string id) { }

    [HttpPost]
    [RequirePermission("write:board")]
    public IActionResult CreateBoard(BoardDto dto) { }

    [HttpDelete("{id}")]
    [RequirePermission("delete:board")]
    public IActionResult DeleteBoard(string id) { }

    // Mix: policy statica per logica complessa
    [HttpPost("{id}/approve")]
    [Authorize(Policy = "CanApproveDeal")]
    public IActionResult ApproveDeal(string id) { }
}
```

**Vantaggi:**
- **Zero boilerplate**: aggiungi 100 endpoint senza toccare Program.cs
- **Convention over configuration**: naming pattern `permission:{action}:{resource}`
- **Manutenibilità**: cambi logica in un punto solo (PermissionPolicyProvider)

---

### OPZIONE 2: Policy Statiche (Logica Complessa)

### OPZIONE 2: Policy Statiche (Logica Complessa)

**Scenario**: Autorizzazione dipende da ownership risorsa, combinazione ruoli, o logica business.

### STEP 1: Registrazione Policy (Program.cs / Startup.cs)

```csharp
// Posizione: dopo AddAuthentication(), prima di AddControllers()
builder.Services.AddAuthorization(options =>
{
    // Pattern 1: Policy basata su ruolo/claim semplice
    options.AddPolicy("RequireAdminRole", policy => 
        policy.RequireRole("Admin"));
    
    options.AddPolicy("RequireEmailVerified", policy =>
        policy.RequireClaim("email_verified", "true"));

    // Pattern 2: Policy con custom requirement (logica complessa)
    options.AddPolicy("CanModifyResource", policy =>
        policy.Requirements.Add(new ResourceOwnershipRequirement()));
    
    // Pattern 3: Policy composita
    options.AddPolicy("SeniorTrader", policy =>
    {
        policy.RequireRole("Trader");
        policy.RequireClaim("seniority_level", "Senior", "Lead");
        policy.Requirements.Add(new MinimumTenureRequirement(yearsRequired: 3));
    });
});
```

**Naming convention**: 
- Verbi per azioni: `CanModify`, `CanView`, `CanDelete`
- Sostantivi per stati: `RequireAdminRole`, `IsEmailVerified`

---

### STEP 2: Custom Requirement (file separato: Requirements/XxxRequirement.cs)

```csharp
using Microsoft.AspNetCore.Authorization;

namespace YourApp.Authorization.Requirements;

/// <summary>
/// Verifica che l'utente sia proprietario della risorsa richiesta.
/// Usato per operazioni di modifica/cancellazione.
/// </summary>
public class ResourceOwnershipRequirement : IAuthorizationRequirement
{
    // Opzionale: parametri di configurazione
    public bool AllowAdminOverride { get; init; } = true;
}
```

**Quando creare un Requirement:**
- Logica che dipende da stato esterno (DB, API)
- Regole che combinano User claims + risorsa specifica
- Autorizzazioni configurabili (es. flag da appsettings)

---

### STEP 3: Authorization Handler (file separato: Handlers/XxxHandler.cs)

```csharp
using Microsoft.AspNetCore.Authorization;
using YourApp.Data;

namespace YourApp.Authorization.Handlers;

public class ResourceOwnershipHandler 
    : AuthorizationHandler<ResourceOwnershipRequirement>
{
    private readonly IResourceRepository _repo;
    private readonly ILogger<ResourceOwnershipHandler> _logger;

    public ResourceOwnershipHandler(
        IResourceRepository repo, 
        ILogger<ResourceOwnershipHandler> logger)
    {
        _repo = repo;
        _logger = logger;
    }

    protected override async Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        ResourceOwnershipRequirement requirement)
    {
        // 1. Estrai identificatore utente
        var userId = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        if (string.IsNullOrEmpty(userId))
        {
            _logger.LogWarning("User ID claim non trovato");
            return; // Fail silenzioso: non chiamare context.Fail()
        }

        // 2. Recupera risorsa dal context (passata manualmente, vedi nota sotto)
        if (context.Resource is not HttpContext httpContext)
            return;

        var resourceId = httpContext.GetRouteValue("id")?.ToString();
        if (string.IsNullOrEmpty(resourceId))
            return;

        // 3. Logica di business
        var resource = await _repo.GetByIdAsync(resourceId);
        if (resource == null)
            return;

        // 4. Valutazione
        if (resource.OwnerId == userId)
        {
            context.Succeed(requirement);
            return;
        }

        // Override per admin (se configurato nel requirement)
        if (requirement.AllowAdminOverride && 
            context.User.IsInRole("Admin"))
        {
            _logger.LogInformation(
                "Admin override applicato per risorsa {ResourceId}", 
                resourceId);
            context.Succeed(requirement);
        }

        // NON chiamare context.Fail() a meno di voler bloccare altri handler
    }
}
```

**Registrazione handler** (Program.cs):
```csharp
builder.Services.AddScoped<IAuthorizationHandler, ResourceOwnershipHandler>();
```

**Regole critiche:**
- `context.Succeed(requirement)`: autorizzazione concessa
- `return` senza chiamare nulla: handler neutro (lascia decidere altri)
- `context.Fail()`: blocca TUTTI gli altri handler (usare raramente)

---

### STEP 4: Decorazione Controller

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace YourApp.Controllers;

[ApiController]
[Route("api/resources")]
[Authorize] // Policy di default: richiede autenticazione
public class ResourcesController : ControllerBase
{
    // Policy a livello di singola action
    [HttpGet]
    [Authorize(Policy = "RequireEmailVerified")]
    public async Task<IActionResult> GetAll()
    {
        // ...
    }

    [HttpPut("{id}")]
    [Authorize(Policy = "CanModifyResource")]
    public async Task<IActionResult> Update(string id, ResourceDto dto)
    {
        // Se arrivi qui, la policy è passata
        // ...
    }

    // Combinazione di policy (AND logico)
    [HttpDelete("{id}")]
    [Authorize(Policy = "CanModifyResource")]
    [Authorize(Policy = "RequireAdminRole")]
    public async Task<IActionResult> Delete(string id)
    {
        // Entrambe le policy devono passare
        // ...
    }
}
```

**Pattern avanzato: policy inline (scenari one-off)**
```csharp
[HttpPost("promote")]
[Authorize(Roles = "Admin,SuperUser")] // Shortcut per policy semplice
public IActionResult PromoteUser(string userId) { }
```

---

