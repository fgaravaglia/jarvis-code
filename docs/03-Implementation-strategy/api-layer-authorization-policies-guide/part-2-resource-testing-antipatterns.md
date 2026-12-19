# Autorizzazione .NET - Resource-Based, Testing, Anti-Pattern

## Gestione Resource-Based Authorization

**Problema**: alcuni handler necessitano della risorsa specifica (es. `dealId`).

### Opzione A: Estrazione da Route (usata nell'esempio sopra)
```csharp
var resourceId = httpContext.GetRouteValue("id")?.ToString();
```

### Opzione B: Autorizzazione Imperativa (quando serve logica nel controller)
```csharp
[HttpPut("{id}")]
public async Task<IActionResult> Update(
    string id, 
    ResourceDto dto,
    [FromServices] IAuthorizationService authService)
{
    var resource = await _repo.GetByIdAsync(id);
    
    var authResult = await authService.AuthorizeAsync(
        User, 
        resource, // Passi l'oggetto risorsa
        "CanModifyResource");

    if (!authResult.Succeeded)
        return Forbid();

    // Continua con l'update
}
```

**Quando usare B:**
- Necessiti della risorsa completa (non solo ID)
- Logica di autorizzazione dipende da stato mutevole della risorsa
- Vuoi messaggi di errore personalizzati

**Trade-off**: B bypassa il decoratore `[Authorize]` → documentalo come scelta architetturale.

---

## Testing

### Test Policy Provider (Unit)

```csharp
public class PermissionPolicyProviderTests
{
    [Fact]
    public async Task GetPolicyAsync_ValidPermission_GeneratesPolicy()
    {
        // Arrange
        var options = Options.Create(new AuthorizationOptions());
        var provider = new PermissionPolicyProvider(options);

        // Act
        var policy = await provider.GetPolicyAsync("RequirePermission:read:board");

        // Assert
        Assert.NotNull(policy);
        Assert.Contains(policy.Requirements, 
            r => r is ClaimsAuthorizationRequirement claim && 
                 claim.ClaimType == "permission" && 
                 claim.AllowedValues.Contains("read:board"));
    }

    [Fact]
    public async Task GetPolicyAsync_StaticPolicy_FallsBackToDefault()
    {
        // Arrange
        var options = Options.Create(new AuthorizationOptions());
        options.Value.AddPolicy("CustomPolicy", p => p.RequireRole("Admin"));
        var provider = new PermissionPolicyProvider(options);

        // Act
        var policy = await provider.GetPolicyAsync("CustomPolicy");

        // Assert
        Assert.NotNull(policy);
        Assert.Contains(policy.Requirements, r => r is RolesAuthorizationRequirement);
    }
}
```

### Test Handler (Unit)
```csharp
public class ResourceOwnershipHandlerTests
{
    [Fact]
    public async Task HandleRequirementAsync_OwnerUser_Succeeds()
    {
        // Arrange
        var repo = new Mock<IResourceRepository>();
        repo.Setup(r => r.GetByIdAsync("123"))
            .ReturnsAsync(new Resource { OwnerId = "user1" });

        var handler = new ResourceOwnershipHandler(repo.Object, Mock.Of<ILogger>());
        
        var user = new ClaimsPrincipal(new ClaimsIdentity(new[]
        {
            new Claim(ClaimTypes.NameIdentifier, "user1")
        }));

        var context = new AuthorizationHandlerContext(
            new[] { new ResourceOwnershipRequirement() },
            user,
            CreateHttpContext("123")); // Mock HttpContext con route value

        // Act
        await handler.HandleRequirementAsync(context, new ResourceOwnershipRequirement());

        // Assert
        Assert.True(context.HasSucceeded);
    }
}
```

### Test Integration (Controller)
```csharp
[Fact]
public async Task Update_NonOwner_Returns403()
{
    var client = _factory.CreateClient();
    client.DefaultRequestHeaders.Authorization = 
        new AuthenticationHeaderValue("Bearer", _nonOwnerToken);

    var response = await client.PutAsJsonAsync("/api/resources/123", new ResourceDto());

    Assert.Equal(HttpStatusCode.Forbidden, response.StatusCode);
}
```

---

## Checklist per AI Assistant

**PRIMA DI INIZIARE: Scegli l'approccio**

- [ ] Conta policy necessarie:
  - [ ] 10+ policy simili (solo claim/ruolo diverso) → Usa PermissionPolicyProvider
  - [ ] 3-5 policy con logica custom → Usa Policy Statiche
  - [ ] Mix → Combina entrambi

**Se usi PermissionPolicyProvider (OPZIONE 1):**

- [ ] `PermissionPolicyProvider` implementa `IAuthorizationPolicyProvider`
- [ ] Gestisce fallback a `DefaultAuthorizationPolicyProvider` per policy statiche
- [ ] Attributo `RequirePermissionAttribute` usa naming convention corretta
- [ ] Provider registrato come Singleton in Program.cs
- [ ] Documentato il pattern di naming (es. `permission:{action}:{resource}`)

**Se usi Policy Statiche (OPZIONE 2):**

- [ ] Policy registrata in `AddAuthorization()` con nome semantico
- [ ] Requirement implementa `IAuthorizationRequirement` (anche se vuoto)
- [ ] Handler:
  - [ ] Eredita da `AuthorizationHandler<TRequirement>`
  - [ ] Riceve dipendenze via constructor injection
  - [ ] Usa `context.Succeed()` per autorizzare
  - [ ] NON usa `context.Fail()` a meno di necessità esplicita
  - [ ] Logga eventi significativi (override admin, risorse non trovate)
- [ ] Handler registrato come scoped/transient in DI
- [ ] Controller decorato con `[Authorize(Policy = "...")]`
- [ ] Documentati trade-off se usi autorizzazione imperativa

---

## Anti-Pattern da Evitare

### ❌ ANTI-PATTERN 1: Esplosione di Policy per Permessi Semplici
```csharp
// SBAGLIATO: 50+ policy identiche
options.AddPolicy("CanReadBoard", policy => 
    policy.RequireClaim("permission", "read:board"));
options.AddPolicy("CanWriteBoard", policy => 
    policy.RequireClaim("permission", "write:board"));
options.AddPolicy("CanReadUser", policy => 
    policy.RequireClaim("permission", "read:user"));
// ... decine di duplicati
```

### ✅ Corretto: Policy Provider Dinamico
```csharp
// Registra una volta
builder.Services.AddSingleton<IAuthorizationPolicyProvider, PermissionPolicyProvider>();

// Usa infinite volte
[RequirePermission("read:board")]
[RequirePermission("write:board")]
[RequirePermission("read:user")]
```

---

### ❌ ANTI-PATTERN 2: Logica di autorizzazione nel controller
```csharp
// SBAGLIATO
public IActionResult Update(string id)
{
    if (!User.IsInRole("Admin") && !IsOwner(id))
        return Forbid();
    // ...
}
```

### ✅ Corretto: delega alla policy
```csharp
[Authorize(Policy = "CanModifyResource")]
public IActionResult Update(string id) { /* ... */ }
```

---

### ❌ ANTI-PATTERN 3: Policy troppo specifiche
```csharp
// SBAGLIATO: una policy per risorsa
options.AddPolicy("CanModifyDeal123", ...);
options.AddPolicy("CanModifyDeal456", ...);
```

### ✅ Corretto: policy generica + parametri
```csharp
options.AddPolicy("CanModifyDeal", policy =>
    policy.Requirements.Add(new ResourceOwnershipRequirement()));
```

---

### ❌ ANTI-PATTERN 4: Handler senza logging
```csharp
// SBAGLIATO: fallimento silenzioso senza traccia
if (resource.OwnerId != userId)
    return;
```

### ✅ Corretto: audit trail
```csharp
if (resource.OwnerId != userId)
{
    _logger.LogWarning(
        "User {UserId} tentativo accesso risorsa {ResourceId} (owner: {OwnerId})",
        userId, resourceId, resource.OwnerId);
    return;
}
```

---

