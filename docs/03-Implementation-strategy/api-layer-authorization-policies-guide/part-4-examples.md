# Autorizzazione .NET - Esempi End-to-End

## Esempio Completo Fine-to-End

**Scenario**: Sistema di board collaborativi con permessi CRUD + ownership.

**Strategia**: Mix di approcci
- Permessi base (read/write) → Policy Provider
- Logica complessa (ownership) → Policy Statiche

---

### 1. Infrastruttura Policy Provider

**Authorization/PermissionPolicyProvider.cs**
```csharp
namespace YourApp.Authorization;

public class PermissionPolicyProvider : IAuthorizationPolicyProvider
{
    private const string PermissionPrefix = "RequirePermission:";
    private readonly DefaultAuthorizationPolicyProvider _fallback;

    public PermissionPolicyProvider(IOptions<AuthorizationOptions> options)
    {
        _fallback = new DefaultAuthorizationPolicyProvider(options);
    }

    public Task<AuthorizationPolicy?> GetPolicyAsync(string policyName)
    {
        if (policyName.StartsWith(PermissionPrefix))
        {
            var permission = policyName.Substring(PermissionPrefix.Length);
            var policy = new AuthorizationPolicyBuilder()
                .RequireAuthenticatedUser()
                .RequireClaim("permission", permission)
                .Build();
            return Task.FromResult<AuthorizationPolicy?>(policy);
        }

        return _fallback.GetPolicyAsync(policyName);
    }

    public Task<AuthorizationPolicy> GetDefaultPolicyAsync() => 
        _fallback.GetDefaultPolicyAsync();

    public Task<AuthorizationPolicy?> GetFallbackPolicyAsync() => 
        _fallback.GetFallbackPolicyAsync();
}
```

**Authorization/RequirePermissionAttribute.cs**
```csharp
namespace YourApp.Authorization;

public class RequirePermissionAttribute : AuthorizeAttribute
{
    public RequirePermissionAttribute(string permission)
    {
        Policy = $"RequirePermission:{permission}";
    }
}
```

---

### 2. Policy Statica per Ownership

**Requirements/BoardOwnershipRequirement.cs**
```csharp
namespace YourApp.Authorization.Requirements;

/// <summary>
/// Verifica che l'utente sia il creatore del board o un collaboratore.
/// </summary>
public class BoardOwnershipRequirement : IAuthorizationRequirement { }
```

**Handlers/BoardOwnershipHandler.cs**
```csharp
namespace YourApp.Authorization.Handlers;

public class BoardOwnershipHandler : AuthorizationHandler<BoardOwnershipRequirement>
{
    private readonly IBoardRepository _repo;

    public BoardOwnershipHandler(IBoardRepository repo) => _repo = repo;

    protected override async Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        BoardOwnershipRequirement requirement)
    {
        var userId = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        if (userId == null) return;

        if (context.Resource is not HttpContext httpContext) return;
        var boardId = httpContext.GetRouteValue("id")?.ToString();
        if (boardId == null) return;

        var board = await _repo.GetByIdAsync(boardId);
        if (board == null) return;

        // Logica: creatore o collaboratore autorizzato
        if (board.CreatedBy == userId || board.Collaborators.Contains(userId))
            context.Succeed(requirement);
    }
}
```

---

### 3. Registrazione (Program.cs)

```csharp
// 1. Registra Policy Provider per permessi dinamici
builder.Services.AddSingleton<IAuthorizationPolicyProvider, PermissionPolicyProvider>();

// 2. Registra policy statiche per logica complessa
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanModifyBoard", policy =>
        policy.Requirements.Add(new BoardOwnershipRequirement()));
});

// 3. Registra handler
builder.Services.AddScoped<IAuthorizationHandler, BoardOwnershipHandler>();
```

---

### 4. Controller (Mix di Approcci)

```csharp
[ApiController]
[Route("api/boards")]
public class BoardsController : ControllerBase
{
    // Permessi base → Policy dinamica (zero config)
    [HttpGet]
    [RequirePermission("read:board")]
    public async Task<IActionResult> GetAll() 
    { 
        // Chiunque con claim permission:read:board
    }

    [HttpGet("{id}")]
    [RequirePermission("read:board")]
    public async Task<IActionResult> GetById(string id) 
    { 
        // Permesso base, non serve ownership
    }

    // Operazioni critiche → Policy statica (ownership check)
    [HttpPut("{id}")]
    [Authorize(Policy = "CanModifyBoard")]
    public async Task<IActionResult> Update(string id, BoardDto dto)
    {
        // Solo creatore o collaboratori arrivano qui
        // Policy verifica ownership tramite handler custom
    }

    [HttpDelete("{id}")]
    [Authorize(Policy = "CanModifyBoard")]
    public async Task<IActionResult> Delete(string id)
    {
        // Stesso check di ownership
    }

    // Mix: permesso base + ownership
    [HttpPost("{id}/collaborators")]
    [RequirePermission("write:board")] // Claim base
    [Authorize(Policy = "CanModifyBoard")] // + Ownership
    public async Task<IActionResult> AddCollaborator(string id, string userId)
    {
        // Entrambe le policy devono passare (AND logico)
    }
}
```

**Vantaggi di questo approccio ibrido:**
- **Scalabilità**: aggiungi 50 endpoint CRUD senza toccare Program.cs
- **Flessibilità**: logica custom dove serve (ownership, limiti, audit)
- **Manutenibilità**: permessi base cambiano dal sistema di identity, ownership resta in codice

---

## Esempio Alternativo: Solo Policy Dinamiche

**Scenario**: Microservizio CRUD puro senza ownership (es. servizio di configurazione).

**1. Program.cs**
```csharp
builder.Services.AddSingleton<IAuthorizationPolicyProvider, PermissionPolicyProvider>();
// Nessuna policy statica necessaria
```

**2. Controller (ConfigurationController.cs)**
```csharp
[ApiController]
[Route("api/config")]
public class ConfigurationController : ControllerBase
{
    [HttpGet]
    [RequirePermission("read:config")]
    public IActionResult GetAll() { }

    [HttpPost]
    [RequirePermission("write:config")]
    public IActionResult Create(ConfigDto dto) { }

    [HttpPut("{id}")]
    [RequirePermission("write:config")]
    public IActionResult Update(string id, ConfigDto dto) { }

    [HttpDelete("{id}")]
    [RequirePermission("delete:config")]
    public IActionResult Delete(string id) { }
}
```

**Vantaggio**: Zero file extra (nessun Requirement, nessun Handler), solo attributi.

---

## Esempio Alternativo: Solo Policy Statiche (Legacy)

**Scenario**: Sistema legacy con 5 ruoli fissi e logica complessa.

**1. Program.cs**
```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanModifyDeal", policy =>
        policy.Requirements.Add(new DealOwnershipRequirement()));
    
    options.AddPolicy("CanApproveDeal", policy =>
    {
        policy.RequireRole("Trader");
        policy.RequireClaim("seniority", "Senior", "Lead");
        policy.Requirements.Add(new DealAmountLimitRequirement(1_000_000));
    });
});

builder.Services.AddScoped<IAuthorizationHandler, DealOwnershipHandler>();
builder.Services.AddScoped<IAuthorizationHandler, DealAmountLimitHandler>();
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

    [HttpPost("{id}/approve")]
    [Authorize(Policy = "CanApproveDeal")]
    public async Task<IActionResult> Approve(string id)
    {
        // Trader senior/lead con limit check
        // ...
    }
}
```

---

