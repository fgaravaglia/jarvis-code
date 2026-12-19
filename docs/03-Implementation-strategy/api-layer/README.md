# REST API .NET - Best Practices con Extension Methods

## Struttura Progetto

```
YourApi/
├── Controllers/
│   ├── AdvisoryController.cs
│   └── ErrorController.cs
├── DTOs/                               # Request/Response contracts
├── Extensions/
│   ├── ServiceCollectionExtensions.cs  # Registrazione dipendenze
│   ├── WebApplicationExtensions.cs     # Configurazione middleware
│   └── SwaggerExtensions.cs            # Configurazione Swagger
├── Middleware/                         # Exception handling, Custom logging
├── Program.cs                          # Bootstrap minimo
├── appsettings.json
└── appsettings.Development.json
```

---


## File di questa guida

Questa guida e stata divisa in parti: carica solo quella che ti serve.

| File | Contenuto |
| --- | --- |
| `part-1-startup-di-swagger.md` | Program.cs, registrazione dipendenze, Swagger |
| `part-2-pipeline-controllers-errors.md` | Pipeline middleware, controller esempio, global exception handler |
| `part-3-config-checklist-antipatterns.md` | appsettings.json, .csproj, action points, anti-pattern |
