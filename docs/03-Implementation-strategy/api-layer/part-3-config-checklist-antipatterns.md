# REST API .NET - Configurazione e Checklist

## 7. appsettings.json - Configurazione Serilog

```json
{
  "Serilog": {
    "Using": ["Serilog.Sinks.Console", "Serilog.Sinks.File"],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.AspNetCore": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/api-.log",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 30,
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}"
        }
      }
    ],
    "Enrich": ["FromLogContext", "WithMachineName", "WithThreadId"]
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=YourDb;Trusted_Connection=True;"
  },
  "Cors": {
    "AllowedOrigins": "http://localhost:4200,https://yourfrontend.com"
  }
}
```

---

## 8. .csproj - Configurazione Progetto

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    
    <!-- Genera XML per Swagger -->
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    
    <!-- Ignora warning per metodi pubblici senza XML comments -->
    <NoWarn>$(NoWarn);1591</NoWarn>
  </PropertyGroup>

  <ItemGroup>
    <!-- ASP.NET Core packages -->
    <PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="8.0.0" />
    <PackageReference Include="Microsoft.AspNetCore.Mvc.Versioning" Version="5.1.0" />
    <PackageReference Include="Microsoft.AspNetCore.Mvc.Versioning.ApiExplorer" Version="5.1.0" />
    <PackageReference Include="Swashbuckle.AspNetCore" Version="6.5.0" />
    
    <!-- Validation and Mapping -->
    <PackageReference Include="FluentValidation.AspNetCore" Version="11.3.0" />
    <PackageReference Include="AutoMapper.Extensions.Microsoft.DependencyInjection" Version="12.0.1" />
    
    <!-- Logging and Monitoring -->
    <PackageReference Include="Serilog.AspNetCore" Version="8.0.0" />
    <PackageReference Include="Serilog.Sinks.Console" Version="5.0.0" />
    <PackageReference Include="Serilog.Sinks.File" Version="5.0.0" />
    
    <!-- Security and Rate Limiting -->
    <PackageReference Include="AspNetCoreRateLimit" Version="5.0.0" />
    <PackageReference Include="Microsoft.AspNetCore.DataProtection" Version="8.0.0" />
  </ItemGroup>
</Project>
```

---

## Action Points Immediati

1. **Crea le 3 extension classes**: `ServiceCollectionExtensions`, `SwaggerExtensions`, `WebApplicationExtensions`. Program.cs diventa 20 righe.

2. **Abilita XML Documentation**: `<GenerateDocumentationFile>true</GenerateDocumentationFile>` nel .csproj. Swagger auto-documentato dai commenti.

3. **Implementa ErrorController**: Gestione centralizzata eccezioni. Elimini try-catch in ogni action, log strutturato automatico.

4. **Health checks immediati**: `/health/ready` e `/health/live`. Essenziali per load balancer GCP/Azure.

5. **Structured logging day 1**: Serilog configurato in `appsettings.json`. Query sui log banali quando debuggi Oracle/MongoDB.

---

## Anti-Pattern da Evitare

- **Program.cs di 200 righe**: Tutto inline senza extension methods. Illeggibile e non testabile.
- **Magic strings**: Connection string hardcoded. Usa `IConfiguration` e appsettings.
- **Log non strutturati**: `$"Creating {id}"`. Usa properties: `"Creating {AdvisoryId}", id`.
- **Exception swallowing**: `catch (Exception) { return BadRequest(); }` senza log. Usa global handler.
- **Swagger senza XML**: Documentazione manuale. I commenti triple-slash generano tutto.
