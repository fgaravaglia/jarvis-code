# REST API .NET - Startup, DI, Swagger

## 1. Program.cs - Minimalista

```csharp
using Serilog;
using YourApi.Extensions;

// Bootstrap Serilog PRIMA di tutto
// Perché: cattura anche errori di startup
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .WriteTo.File("logs/api-.log", rollingInterval: RollingInterval.Day)
    .Enrich.FromLogContext()
    .CreateLogger();

try
{
    var builder = WebApplication.CreateBuilder(args);
    
    // Serilog come logger principale
    builder.Host.UseSerilog();
    
    // Extension methods per pulizia
    builder.Services.AddApiServices(builder.Configuration);
    builder.Services.AddApiSwagger();
    builder.Services.AddApiHealthChecks(builder.Configuration);
    
    var app = builder.Build();
    
    // Configura middleware pipeline
    app.ConfigureApiMiddleware();
    
    Log.Information("API started successfully");
    app.Run();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Application startup failed");
}
finally
{
    Log.CloseAndFlush();
}
```

---

## 2. ServiceCollectionExtensions.cs - Registrazione Dipendenze

```csharp
using System.Text.Json.Serialization;
using Microsoft.Extensions.Diagnostics.HealthChecks;

namespace YourApi.Extensions;

public static class ServiceCollectionExtensions
{
    /// <summary>
    /// Registra tutti i servizi core dell'API
    /// </summary>
    public static IServiceCollection AddApiServices(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        // Controllers con configurazione JSON
        services.AddControllers()
            .AddJsonOptions(options =>
            {
                // camelCase per proprietà (standard REST)
                options.JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
                
                // Ignora null nelle response (riduce payload)
                options.JsonSerializerOptions.DefaultIgnoreCondition = 
                    JsonIgnoreCondition.WhenWritingNull;
                
                // Enum come stringhe (leggibile in Swagger/Postman)
                options.JsonSerializerOptions.Converters.Add(
                    new JsonStringEnumConverter());
                
                // Formattazione compatta in produzione
                options.JsonSerializerOptions.WriteIndented = false;
            });
        
        services.AddEndpointsApiExplorer();
        
        // CORS se necessario
        services.AddCors(options =>
        {
            options.AddPolicy("AllowFrontend", builder =>
            {
                builder
                    .WithOrigins(configuration["Cors:AllowedOrigins"]?.Split(',') ?? Array.Empty<string>())
                    .AllowAnyMethod()
                    .AllowAnyHeader()
                    .AllowCredentials();
            });
        });
        
        // Registra i tuoi servizi applicativi
        // Perché: centralizza la DI, facile da testare e mockare
        services.AddScoped<IAdvisoryService, AdvisoryService>();
        services.AddScoped<IAdvisoryRepository, AdvisoryRepository>();
        
        // Database contexts (esempio per Entity Framework)
        // services.AddDbContext<AppDbContext>(options =>
        //     options.UseSqlServer(configuration.GetConnectionString("DefaultConnection")));
        
        return services;
    }
    
    /// <summary>
    /// Configura health checks per monitoraggio infrastruttura
    /// </summary>
    public static IServiceCollection AddApiHealthChecks(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        services.AddHealthChecks()
            .AddCheck("self", () => HealthCheckResult.Healthy())
            // Aggiungi check DB quando necessario
            // .AddSqlServer(configuration.GetConnectionString("DefaultConnection"))
            // .AddMongoDb(configuration.GetConnectionString("MongoDB"))
            ;
        
        return services;
    }
}
```

---

## 3. SwaggerExtensions.cs - Configurazione Swagger

```csharp
using System.Reflection;
using Microsoft.OpenApi.Models;

namespace YourApi.Extensions;

public static class SwaggerExtensions
{
    /// <summary>
    /// Configura Swagger con documentazione automatica da XML comments
    /// </summary>
    public static IServiceCollection AddApiSwagger(this IServiceCollection services)
    {
        services.AddSwaggerGen(options =>
        {
            // Metadata API
            options.SwaggerDoc("v1", new OpenApiInfo
            {
                Title = "Sales Solutions API",
                Version = "v1",
                Description = "REST API per DPA - Advisory Forex/Investimenti",
                Contact = new OpenApiContact
                {
                    Name = "Tech Team",
                    Email = "team@unicredit.com"
                }
            });
            
            // Includi commenti XML nello Swagger
            // Perché: genera documentazione automatica dai summary dei controller
            var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
            var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
            
            if (File.Exists(xmlPath))
            {
                options.IncludeXmlComments(xmlPath);
            }
            
            // JWT Bearer in Swagger UI
            // Perché: permette di testare endpoint protetti direttamente da Swagger
            options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
            {
                Description = "JWT Authorization header. Esempio: 'Bearer {token}'",
                Name = "Authorization",
                In = ParameterLocation.Header,
                Type = SecuritySchemeType.Http,
                Scheme = "bearer",
                BearerFormat = "JWT"
            });
            
            options.AddSecurityRequirement(new OpenApiSecurityRequirement
            {
                {
                    new OpenApiSecurityScheme
                    {
                        Reference = new OpenApiReference
                        {
                            Type = ReferenceType.SecurityScheme,
                            Id = "Bearer"
                        }
                    },
                    Array.Empty<string>()
                }
            });
            
            // Ordina endpoint per tag (migliora leggibilità)
            options.OrderActionsBy(desc => 
                $"{desc.ActionDescriptor.RouteValues["controller"]}_{desc.HttpMethod}");
        });
        
        return services;
    }
}
```

---

