# Autorizzazione .NET - Configurazione Avanzata

## Configurazione Avanzata

### Policy Provider con Logica Composita

Per permessi che richiedono **claim + ruolo** ma restano parametrici:

```csharp
public class AdvancedPermissionPolicyProvider : IAuthorizationPolicyProvider
{
    private const string PermissionPrefix = "RequirePermission:";
    private readonly DefaultAuthorizationPolicyProvider _fallback;

    public AdvancedPermissionPolicyProvider(IOptions<AuthorizationOptions> options)
    {
        _fallback = new DefaultAuthorizationPolicyProvider(options);
    }

    public Task<AuthorizationPolicy?> GetPolicyAsync(string policyName)
    {
        if (policyName.StartsWith(PermissionPrefix))
        {
            var parts = policyName.Substring(PermissionPrefix.Length).Split(':');
            var permission = parts[0]; // es. "read"
            var resource = parts.Length > 1 ? parts[1] : null; // es. "board"

            var policyBuilder = new AuthorizationPolicyBuilder()
                .RequireAuthenticatedUser()
                .RequireClaim("permission", $"{permission}:{resource}");

            // Regola extra: write/delete richiedono ruolo Trader
            if (permission is "write" or "delete")
            {
                policyBuilder.RequireRole("Trader", "Admin");
            }

            return Task.FromResult<AuthorizationPolicy?>(policyBuilder.Build());
        }

        return _fallback.GetPolicyAsync(policyName);
    }

    // ... GetDefaultPolicyAsync, GetFallbackPolicyAsync
}

// Uso: [RequirePermission("write:board")] → verifica claim + ruolo automaticamente
```

---

### Policy con Fallback (AllowAnonymous su action specifica)
```csharp
[Authorize(Policy = "RequireLogin")] // Controller-level
public class AccountController : ControllerBase
{
    [AllowAnonymous] // Override per singola action
    [HttpPost("register")]
    public IActionResult Register() { }
}
```

### Policy da Configuration
```csharp
// appsettings.json
{
  "Authorization": {
    "MinimumTenureYears": 3
  }
}

// Program.cs
var minTenure = builder.Configuration.GetValue<int>("Authorization:MinimumTenureYears");
options.AddPolicy("SeniorEmployee", policy =>
    policy.Requirements.Add(new MinimumTenureRequirement(minTenure)));
```

---

## Domande da Risolvere Prima di Implementare

**PASSO 0: Scegli l'Approccio Corretto**

```
Conta quante policy servono per il tuo dominio:
├─ 10+ policy quasi identiche (solo claim diverso)
│   └─ Usa OPZIONE 1: PermissionPolicyProvider
│
├─ 3-5 policy con logica custom
│   └─ Usa OPZIONE 2: Policy Statiche + Requirement
│
└─ Mix (permessi semplici + logica complessa)
    └─ Combina: PermissionPolicyProvider + Policy Statiche
```

**Poi rispondi:**

1. **La regola cambierà spesso?** → Preferisci requirement custom su ruoli hard-coded
2. **Serve lo stato della risorsa?** → Usa autorizzazione imperativa o estrai da route
3. **Admin deve avere override?** → Parametrizza nel requirement
4. **Serve audit?** → Inietta `ILogger` nell'handler
5. **Devo combinare più condizioni?** → Policy composita con multipli requirement

---

## Output Atteso dall'AI

**Prima di generare codice, l'AI deve identificare lo scenario:**

1. **Assessment iniziale**: 
   - "Hai bisogno di 10+ policy simili? → Genero PermissionPolicyProvider"
   - "Hai logica complessa (ownership, business rules)? → Genero Requirement + Handler"

**Per OPZIONE 1 (Policy Dinamiche):**

1. **File PermissionPolicyProvider** con:
   - Implementazione `IAuthorizationPolicyProvider`
   - Fallback a DefaultAuthorizationPolicyProvider
   - XML doc su pattern naming supportato
2. **File RequirePermissionAttribute** con esempio d'uso
3. **Blocco registrazione** in Program.cs
4. **Test unitario** per policy generation
5. **Snippet controller** con 3+ esempi di permessi diversi

**Per OPZIONE 2 (Policy Statiche):**

1. **Blocco registrazione** (Program.cs) con commento sul perché di quella policy
2. **File Requirement** con XML doc che spiega la regola
3. **File Handler** con:
   - Dependency injection esplicita
   - Gestione errori (claim mancanti, risorsa null)
   - Logging di eventi chiave
   - Commenti sul `context.Succeed()` vs `return`
4. **Snippet decorazione controller** con esempio d'uso
5. **Test unitario** base per l'handler

---

