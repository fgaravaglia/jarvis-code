# Autorizzazione .NET - Riferimenti Rapidi

## Tabella Comparativa: Quale Approccio Usare?

| Criterio | Policy Dinamiche (Provider) | Policy Statiche (Requirement) | Mix |
|----------|----------------------------|-------------------------------|-----|
| **Numero policy** | 10+ identiche | 3-5 diverse | Entrambi |
| **Complessità logica** | Solo claim/ruolo | Business logic (DB, API) | Semplice + Complessa |
| **File da creare** | 2 (Provider + Attribute) | 3 per policy (Policy + Req + Handler) | 2 + 3N |
| **Scalabilità** | ⭐⭐⭐⭐⭐ Infinite policy | ⭐⭐⭐ Buona | ⭐⭐⭐⭐⭐ |
| **Testabilità** | ⭐⭐⭐⭐ Integration test | ⭐⭐⭐⭐⭐ Unit + Integration | ⭐⭐⭐⭐⭐ |
| **Quando usare** | CRUD, microservizi, OAuth | Ownership, limiti, audit | Applicazioni enterprise |
| **Esempio** | Servizio configurazione | Sistema banking legacy | Board collaborativi |

**Regola pratica:**
- **Inizi con <5 endpoint?** → Policy Statiche (evita over-engineering)
- **Prevedi 20+ endpoint simili?** → Policy Dinamiche (evita duplicazione)
- **Sistema enterprise con entrambi?** → Mix (best of both worlds)

---
```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanModifyDeal", policy =>
        policy.Requirements.Add(new DealOwnershipRequirement()));
});

builder.Services.AddScoped<IAuthorizationHandler, DealOwnershipHandler>();
```

**2. Requirements/DealOwnershipRequirement.cs**
```csharp
namespace YourApp.Authorization.Requirements;

/// <summary>
/// Verifica che l'utente sia il creatore del deal o un admin.
/// </summary>
public class DealOwnershipRequirement : IAuthorizationRequirement { }
```

**3. Handlers/DealOwnershipHandler.cs**
```csharp
namespace YourApp.Authorization.Handlers;

public class DealOwnershipHandler : AuthorizationHandler<DealOwnershipRequirement>
{
    private readonly IDealRepository _repo;

    public DealOwnershipHandler(IDealRepository repo) => _repo = repo;

    protected override async Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        DealOwnershipRequirement requirement)
    {
        var userId = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        if (userId == null) return;

        // Estrai dealId dalla route
        if (context.Resource is not HttpContext httpContext) return;
        var dealId = httpContext.GetRouteValue("id")?.ToString();
        if (dealId == null) return;

        var deal = await _repo.GetByIdAsync(dealId);
        if (deal == null) return;

        // Logica: proprietario o admin
        if (deal.CreatedBy == userId || context.User.IsInRole("Admin"))
            context.Succeed(requirement);
    }
}
```

**4. Controllers/DealsController.cs**
```csharp
[ApiController]
[Route("api/deals")]
public class DealsController : ControllerBase
{
    [HttpPut("{id}")]
    [Authorize(Policy = "CanModifyDeal")]
    public async Task<IActionResult> Update(string id, DealDto dto)
    {
        // Policy garantisce che solo owner/admin arrivano qui
        // ...
    }
}
```

---

## Struttura File Consigliata

### Approccio Mix (Consigliato per Enterprise)

```
YourApp/
├── Authorization/
│   ├── PermissionPolicyProvider.cs        # Policy dinamiche
│   ├── RequirePermissionAttribute.cs      # Attributo custom
│   ├── Requirements/
│   │   ├── BoardOwnershipRequirement.cs   # Policy statiche
│   │   ├── DealAmountLimitRequirement.cs
│   │   └── MinimumTenureRequirement.cs
│   └── Handlers/
│       ├── BoardOwnershipHandler.cs
│       ├── DealAmountLimitHandler.cs
│       └── MinimumTenureHandler.cs
├── Controllers/
│   ├── BoardsController.cs                # Mix: [RequirePermission] + [Authorize(Policy)]
│   └── DealsController.cs
└── Program.cs                              # Provider + Policy statiche
```

### Solo Policy Dinamiche (Microservizi CRUD)

```
YourApp/
├── Authorization/
│   ├── PermissionPolicyProvider.cs
│   └── RequirePermissionAttribute.cs
├── Controllers/
│   └── ConfigurationController.cs         # Solo [RequirePermission]
└── Program.cs                              # Solo Provider
```

### Solo Policy Statiche (Legacy o <5 Policy)

```
YourApp/
├── Authorization/
│   ├── Requirements/
│   │   └── DealOwnershipRequirement.cs
│   └── Handlers/
│       └── DealOwnershipHandler.cs
├── Controllers/
│   └── DealsController.cs                 # Solo [Authorize(Policy)]
└── Program.cs                              # Solo AddAuthorization()
```

---

## Quick Reference

### Ciclo di Vita Valutazione Policy

1. Controller riceve request con `[Authorize(Policy = "X")]`
2. Framework recupera policy "X" dalla configurazione
3. Per ogni requirement nella policy:
   - Trova handler registrati per quel requirement type
   - Esegue `HandleRequirementAsync()` su ogni handler
4. Se almeno un handler chiama `context.Succeed()` per OGNI requirement → autorizzato
5. Se almeno un handler chiama `context.Fail()` → negato (shortcut)
6. Se nessun handler succede → negato per default

### Metodi Chiave AuthorizationHandlerContext

| Metodo | Effetto | Quando Usare |
|--------|---------|--------------|
| `context.Succeed(requirement)` | Marca requirement come soddisfatto | Condizione positiva verificata |
| `context.Fail()` | Blocca immediatamente autorizzazione | Violazione critica (es. ban utente) |
| `return` (nessuna call) | Handler neutro, lascia decidere altri | Condizione non applicabile |

### Scope DI Consigliati

| Servizio | Scope | Motivazione |
|----------|-------|-------------|
| `IAuthorizationHandler` | **Scoped** | Accesso a DB/HttpContext per request |
| Repository iniettati | Scoped | Consistenza transazionale |
| `ILogger` | Singleton | Servizio stateless |

---

**Fine documento. Usa questo come reference per ogni implementazione di policy in .NET.**
