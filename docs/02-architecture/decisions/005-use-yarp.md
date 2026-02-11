# ADR-005: Use YARP as API Gateway

**Status:** Accepterad  
**Datum:** 2025-02-11  
**Beslutsfattare:** Johan Hagman, Andreas Hebert, teamet  
**Teknisk lead:** Andreas Hebert

## Kontext och problem

Vi behöver en API Gateway för att:
- Unified entry point för alla API-anrop
- Routing till rätt microservice
- Authentication och authorization
- Rate limiting
- Request/response logging
- CORS-hantering

Krav:
- .NET-native (eftersom våra services är .NET)
- Hög performance
- Lätt att konfigurera
- Kubernetes-friendly

## Beslut

Vi väljer **YARP (Yet Another Reverse Proxy)** som API Gateway.

## Alternativ som övervägdes

### 1. Kong
**Fördelar:**
- Feature-rich (plugins för allt)
- Community edition gratis
- Bra dokumentation
- Populär

**Nackdelar:**
- Kräver Lua för custom plugins
- Mer komplext att sätta upp
- Inte .NET-native
- Overhead för vår enkla use case

**Varför inte vald:** Overkill för MVP, inte .NET-native

### 2. Nginx
**Fördelar:**
- Mycket beprövat
- Snabbt
- Gratis
- Enkelt för basic routing

**Nackdelar:**
- Konfiguration i config-filer (inte kod)
- Ingen native .NET-integration
- Svårare att debugga
- Mindre flexibelt för komplex logic

**Varför inte vald:** Konfiguration inte code-first

### 3. Ocelot
**Fördelar:**
- .NET-native
- ASP.NET Core
- JSON-baserad konfiguration
- Bra för .NET microservices

**Nackdelar:**
- Mindre aktivt underhållen (maintenance mode)
- Performance inte lika bra som YARP
- Microsoft rekommenderar YARP istället

**Varför inte vald:** Deprecated i favor av YARP

### 4. Envoy
**Fördelar:**
- Service mesh-ready
- Mycket kraftfullt
- CNCF project

**Nackdelar:**
- Komplext att konfigurera
- Overkill för MVP
- Inte .NET-native

**Varför inte vald:** För komplext

## Konsekvenser

### Positiva
- ✅ .NET-native (ASP.NET Core)
- ✅ Microsoft-utvecklat och maintained
- ✅ Excellent performance (proxy overhead <1ms)
- ✅ Code-first konfiguration (C#)
- ✅ Lätt att integrera med .NET auth middleware
- ✅ Hot reload av konfiguration
- ✅ Bra för Kubernetes (health checks, readiness)
- ✅ Enkelt att debugga (samma stack som våra services)

### Negativa
- ⚠️ Relativt nytt (men Microsoft-backed)
- ⚠️ Mindre community-plugins än Kong
- ⚠️ Behöver skriva egen middleware för vissa features

### Risker och mitigering
| Risk | Mitigering |
|------|------------|
| YARP är relativt nytt | Microsoft commitment, används i Bing |
| Saknar vissa features | Skriv custom middleware (enkel i .NET) |
| Performance under extremt hög load | Load testing i PoC 5 |

## Tekniska detaljer

### Arkitektur

```
┌─────────────────────────────────────────┐
│         External Clients                │
│    (Outlook, Rocket.Chat, Webhooks)     │
└────────────────┬────────────────────────┘
                 │
                 │ HTTPS
                 ▼
┌─────────────────────────────────────────┐
│         YARP API Gateway                │
│  ┌──────────────────────────────────┐   │
│  │ Authentication Middleware        │   │
│  └──────────────┬───────────────────┘   │
│  ┌──────────────▼───────────────────┐   │
│  │ Rate Limiting Middleware         │   │
│  └──────────────┬───────────────────┘   │
│  ┌──────────────▼───────────────────┐   │
│  │ Routing (Routes + Clusters)      │   │
│  └──────────────┬───────────────────┘   │
└─────────────────┼───────────────────────┘
                  │
       ┌──────────┼──────────┐
       │          │          │
       ▼          ▼          ▼
┌──────────┐ ┌────────┐ ┌─────────┐
│ Meeting  │ │Presence│ │ Webhook │
│ Service  │ │Service │ │ Handler │
└──────────┘ └────────┘ └─────────┘
```

### Routing Configuration

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

// Add custom middleware
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => { /* ... */ });

builder.Services.AddRateLimiter(options => { /* ... */ });

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();
app.UseRateLimiter();

app.MapReverseProxy();

app.Run();
```

### Configuration (appsettings.json)

```json
{
  "ReverseProxy": {
    "Routes": {
      "meeting-route": {
        "ClusterId": "meeting-cluster",
        "Match": {
          "Path": "/api/meetings/{**catch-all}"
        },
        "Transforms": [
          { "PathPattern": "/meetings/{**catch-all}" }
        ]
      },
      "presence-route": {
        "ClusterId": "presence-cluster",
        "Match": {
          "Path": "/api/presence/{**catch-all}"
        }
      },
      "webhook-route": {
        "ClusterId": "webhook-cluster",
        "Match": {
          "Path": "/webhooks/{**catch-all}"
        }
      }
    },
    "Clusters": {
      "meeting-cluster": {
        "Destinations": {
          "destination1": {
            "Address": "http://meeting-service:8080"
          }
        },
        "HealthCheck": {
          "Active": {
            "Enabled": true,
            "Interval": "00:00:10",
            "Timeout": "00:00:05",
            "Policy": "ConsecutiveFailures",
            "Path": "/health"
          }
        }
      },
      "presence-cluster": {
        "Destinations": {
          "destination1": {
            "Address": "http://presence-service:8080"
          }
        }
      },
      "webhook-cluster": {
        "Destinations": {
          "destination1": {
            "Address": "http://webhook-handler:8080"
          }
        }
      }
    }
  }
}
```

### Custom Middleware (Rate Limiting)

```csharp
public class RateLimitingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly IMemoryCache _cache;

    public RateLimitingMiddleware(RequestDelegate next, IMemoryCache cache)
    {
        _next = next;
        _cache = cache;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var clientId = context.User.Identity?.Name ?? context.Connection.RemoteIpAddress?.ToString();
        var key = $"rate_limit_{clientId}";

        if (!_cache.TryGetValue(key, out int requestCount))
        {
            requestCount = 0;
        }

        if (requestCount >= 60) // 60 requests per minute
        {
            context.Response.StatusCode = 429; // Too Many Requests
            await context.Response.WriteAsync("Rate limit exceeded");
            return;
        }

        _cache.Set(key, requestCount + 1, TimeSpan.FromMinutes(1));
        await _next(context);
    }
}
```

### Request Transformation

```csharp
// Add correlation ID
public class CorrelationIdTransform : RequestTransform
{
    public override ValueTask ApplyAsync(RequestTransformContext context)
    {
        var correlationId = context.HttpContext.Request.Headers["X-Correlation-ID"].FirstOrDefault()
            ?? $"snacka-{DateTimeOffset.UtcNow.ToUnixTimeMilliseconds()}-{Guid.NewGuid():N}";

        context.ProxyRequest.Headers.Add("X-Correlation-ID", correlationId);
        context.HttpContext.Response.Headers.Add("X-Correlation-ID", correlationId);

        return default;
    }
}

// Register
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    .AddTransforms<CorrelationIdTransform>();
```

## Authentication Integration

```csharp
// JWT Bearer authentication
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = "https://adfs.yourdomain.se/adfs";
        options.Audience = "snacka-api";
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true
        };
    });

// Apply to routes
{
  "Routes": {
    "meeting-route": {
      "AuthorizationPolicy": "authenticated",
      // ...
    }
  }
}
```

## Health Checks

```csharp
// Startup
builder.Services.AddHealthChecks()
    .AddCheck<MeetingServiceHealthCheck>("meeting-service")
    .AddCheck<PresenceServiceHealthCheck>("presence-service");

// Kubernetes readiness
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = _ => true,
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});

// Kubernetes liveness
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("live")
});
```

## Deployment

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
spec:
  replicas: 2
  template:
    spec:
      containers:
      - name: gateway
        image: snacka/api-gateway:latest
        ports:
        - containerPort: 8080
        env:
        - name: ASPNETCORE_ENVIRONMENT
          value: "Production"
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: api-gateway
spec:
  type: LoadBalancer
  ports:
  - port: 443
    targetPort: 8080
  selector:
    app: api-gateway
```

## Monitoring

### Metrics

```csharp
// Program.cs
builder.Services.AddOpenTelemetry()
    .WithMetrics(metrics =>
    {
        metrics.AddPrometheusExporter();
        metrics.AddMeter("Microsoft.AspNetCore.Hosting");
        metrics.AddMeter("Microsoft.AspNetCore.Server.Kestrel");
        metrics.AddMeter("Yarp.ReverseProxy");
    });
```

**Key metrics:**
- Request count per route
- Response time per route (P50, P95, P99)
- Error rate (4xx, 5xx)
- Active connections
- Bytes transferred

## Performance

**Expected overhead:**
- Proxy latency: <1ms (P95)
- Memory: ~100-200MB per instance
- CPU: Minimal (<5% under normal load)

**Throughput:**
- Can handle 10,000+ requests/sekund per instance
- For 5000 möten/dag: ~3.5 req/s average, peak ~10-15 req/s
- **Verdict:** YARP is massively over-provisioned (good!)

## Länkar

- [YARP Documentation](https://microsoft.github.io/reverse-proxy/)
- [YARP GitHub](https://github.com/microsoft/reverse-proxy)
- [Configuration Guide](https://microsoft.github.io/reverse-proxy/articles/config-files.html)

---

*Senast uppdaterad: 2025-02-11*
