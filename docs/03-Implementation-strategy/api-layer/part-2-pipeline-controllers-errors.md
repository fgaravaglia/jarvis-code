# REST API .NET - Pipeline, Controller, Errori

## 4. WebApplicationExtensions.cs - Pipeline Middleware

```csharp
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using HealthChecks.UI.Client;

namespace YourApi.Extensions;

public static class WebApplicationExtensions
{
    /// <summary>
    /// Configura la pipeline middleware dell'API
    /// Ordine critico: exception handler → https → auth → logging → routing
    /// </summary>
    public static WebApplication ConfigureApiMiddleware(this WebApplication app)
    {
        // Exception handler globale
        // Perché: centralizza gestione errori, evita try-catch ripetitivi
        app.UseExceptionHandler("/error");
        
        // Swagger solo in Development
        if (app.Environment.IsDevelopment())
        {
            app.UseSwagger();
            app.UseSwaggerUI(options =>
            {
                options.SwaggerEndpoint("/swagger/v1/swagger.json", "API v1");
                options.RoutePrefix = string.Empty; // Swagger alla root
                options.DisplayRequestDuration(); // Mostra timing request
            });
        }
        
        // HTTPS redirect (disabilita in locale se problematico)
        if (!app.Environment.IsDevelopment())
        {
            app.UseHttpsRedirection();
        }
        
        // CORS (se configurato)
        app.UseCors("AllowFrontend");
        
        // Authentication/Authorization
        app.UseAuthentication();
        app.UseAuthorization();
        
        // Serilog request logging
        // Perché: structured logging di ogni request con timing e status code
        app.UseSerilogRequestLogging(options =>
        {
            options.EnrichDiagnosticContext = (diagnosticContext, httpContext) =>
            {
                // Aggiungi context custom per troubleshooting
                diagnosticContext.Set("UserId", httpContext.User.Identity?.Name);
                diagnosticContext.Set("ClientIP", httpContext.Connection.RemoteIpAddress);
                diagnosticContext.Set("UserAgent", httpContext.Request.Headers.UserAgent);
            };
            
            // Log solo errori e richieste lente in produzione
            options.GetLevel = (httpContext, elapsed, ex) => ex != null
                ? LogEventLevel.Error
                : elapsed > 1000
                    ? LogEventLevel.Warning
                    : LogEventLevel.Information;
        });
        
        // Health checks endpoints
        // /health/ready: tutti i check (DB, cache, etc.) - usato da load balancer
        app.MapHealthChecks("/health/ready", new HealthCheckOptions
        {
            Predicate = _ => true,
            ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
        });
        
        // /health/live: solo check "self" - usato per pod restart
        app.MapHealthChecks("/health/live", new HealthCheckOptions
        {
            Predicate = check => check.Name == "self"
        });
        
        // Map controllers
        app.MapControllers();
        
        return app;
    }
}
```

---

## 5. Controller Esempio

```csharp
namespace YourApi.Controllers;

/// <summary>
/// Gestione advisory forex
/// </summary>
[ApiController]
[Route("api/v1/[controller]")]
[Produces("application/json")]
public class AdvisoryController : ControllerBase
{
    private readonly IAdvisoryService _service;
    private readonly ILogger<AdvisoryController> _logger;
    
    public AdvisoryController(IAdvisoryService service, ILogger<AdvisoryController> logger)
    {
        _service = service;
        _logger = logger;
    }
    
    /// <summary>
    /// Ottieni tutti gli advisory attivi
    /// </summary>
    /// <returns>Lista advisory</returns>
    [HttpGet]
    [ProducesResponseType(typeof(List<AdvisoryResponse>), StatusCodes.Status200OK)]
    public async Task<IActionResult> GetAll()
    {
        var advisories = await _service.GetAllAsync();
        return Ok(advisories);
    }
    
    /// <summary>
    /// Ottieni advisory per ID
    /// </summary>
    /// <param name="id">ID univoco advisory</param>
    [HttpGet("{id:guid}")]
    [ProducesResponseType(typeof(AdvisoryResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetById(Guid id)
    {
        var advisory = await _service.GetByIdAsync(id);
        
        if (advisory == null)
        {
            _logger.LogWarning("Advisory {AdvisoryId} not found", id);
            return NotFound();
        }
        
        return Ok(advisory);
    }
    
    /// <summary>
    /// Crea nuovo advisory
    /// </summary>
    [HttpPost]
    [ProducesResponseType(typeof(AdvisoryResponse), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ProblemDetails), StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> Create([FromBody] CreateAdvisoryRequest request)
    {
        _logger.LogInformation(
            "Creating advisory for client {ClientId}", 
            request.ClientId);
        
        var advisory = await _service.CreateAsync(request);
        
        // 201 Created con Location header (REST standard)
        return CreatedAtAction(
            nameof(GetById),
            new { id = advisory.Id },
            advisory);
    }
    
    /// <summary>
    /// Aggiorna advisory esistente
    /// </summary>
    [HttpPut("{id:guid}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> Update(Guid id, [FromBody] UpdateAdvisoryRequest request)
    {
        var success = await _service.UpdateAsync(id, request);
        
        if (!success)
            return NotFound();
        
        // 204 No Content (update senza response body)
        return NoContent();
    }
    
    /// <summary>
    /// Elimina advisory
    /// </summary>
    [HttpDelete("{id:guid}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> Delete(Guid id)
    {
        var success = await _service.DeleteAsync(id);
        
        if (!success)
            return NotFound();
        
        return NoContent();
    }
}
```

---

## 6. ErrorController - Global Exception Handler
Ensures that no infrastructure-specific exceptions leak to the client:

```csharp
namespace YourApi.Controllers;

/// <summary>
/// Handler centralizzato per eccezioni non gestite
/// </summary>
[ApiController]
[ApiExplorerSettings(IgnoreApi = true)] // Nasconde da Swagger
public class ErrorController : ControllerBase
{
    private readonly ILogger<ErrorController> _logger;
    
    public ErrorController(ILogger<ErrorController> logger)
    {
        _logger = logger;
    }
    
    /// <summary>
    /// Endpoint per gestione errori globale
    /// Configurato con app.UseExceptionHandler("/error")
    /// </summary>
    [Route("/error")]
    public IActionResult HandleError()
    {
        var context = HttpContext.Features.Get<IExceptionHandlerFeature>();
        var exception = context?.Error;
        
        // Log strutturato con severità
        _logger.LogError(
            exception,
            "Unhandled exception occurred. Path: {Path}",
            HttpContext.Request.Path);
        
        // ProblemDetails RFC 7807 compliant
        var problemDetails = new ProblemDetails
        {
            Status = StatusCodes.Status500InternalServerError,
            Title = "An error occurred processing your request",
            Detail = exception?.Message,
            Instance = HttpContext.Request.Path
        };
        
        // Stack trace solo in Development
        // Perché: in produzione esporre lo stack è un rischio sicurezza
        if (HttpContext.RequestServices
            .GetRequiredService<IWebHostEnvironment>()
            .IsDevelopment())
        {
            problemDetails.Extensions["stackTrace"] = exception?.StackTrace;
            problemDetails.Extensions["exceptionType"] = exception?.GetType().Name;
        }
        
        return StatusCode(
            StatusCodes.Status500InternalServerError,
            problemDetails);
    }
}
```

---

