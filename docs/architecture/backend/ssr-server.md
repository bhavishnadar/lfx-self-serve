---
title: SSR Server Architecture
description: ''
published: true
audience: everyone
service_agent: disabled
copilot: disabled
sales_agent: disabled
---
# SSR Server Architecture {#h_1cb7731886}

## 🖥 Express.js with Angular 20 SSR {#h_f67f8bd5c5}

The LFX application employs a hybrid architecture combining Express.js as the backend server with Angular 20’s built-in server-side rendering capabilities. This design provides both traditional server functionality for API endpoints and modern client-side experience through SSR.

### Architectural Overview {#h_a42215e291}

The server architecture follows a **layered approach** where Express.js handles the HTTP layer while Angular Universal manages the application rendering. This separation allows for:

- **Clear separation of concerns** between server logic and client rendering
- **Optimal performance** through static asset serving and SSR optimization
- **Flexible authentication** that works for both API calls and page rendering
- **Production-ready monitoring** with structured logging and health checks

### Server Initialization Strategy {#h_2944b16689}

The server employs a **dual-mode startup strategy** that automatically detects its execution environment:

- **Development Mode**: Integrates with Angular CLI dev server for hot module replacement
- **Production Mode**: Runs as standalone Node.js application with PM2 process management
- **Build Integration**: Provides request handler for Angular CLI build processes

This approach eliminates the need for separate server configurations across development and production environments.

## 🔧 Angular 20 SSR Integration {#h_4341c80092}

### Static Asset Strategy {#h_037cdf1da0}

The server implements an **aggressive caching strategy** for static assets, serving pre-built Angular browser bundles with long-term cache headers. This approach:

- **Maximizes browser caching** with 1-year expiration for immutable assets
- **Reduces server load** by serving static content directly from filesystem
- **Improves performance** through efficient asset delivery before application logic

### Health Monitoring Architecture {#h_13330d6c13}

The application includes **dedicated health endpoints** designed for load balancers and monitoring systems. These endpoints:

- **Bypass authentication** to allow unrestricted health checks
- **Exclude from logging** to prevent log noise from monitoring systems
- **Provide immediate responses** without application dependency checks

### Structured Logging Strategy {#h_26a498aaff}

The server implements **production-ready logging** using Pino for high-performance structured JSON logs. The logging architecture provides:

- **Automatic request/response logging** with performance metrics and status codes
- **Security-first redaction** automatically removes sensitive headers (authorization, cookies)
- **Smart filtering** excludes health check endpoints from logs to reduce noise
- **Configurable log levels** supporting development debugging and production monitoring

### Authentication Architecture {#h_2fd08fa32c}

Authentication follows a **session-based approach** using Auth0 with express-openid-connect middleware. This design choice provides:

- **Seamless user experience** through secure session management with encrypted cookies
- **Automatic token refresh** to maintain user sessions without interruption
- **Flexible scope management** supporting both UI access and API authentication
- **Standards compliance** following OAuth 2.0 and OpenID Connect specifications

The authentication layer operates at the Express middleware level, ensuring all routes benefit from consistent security policies.

## 🚀 API Routes and Middleware Strategy {#h_7ed87ad61a}

### Middleware Pipeline Architecture {#h_dc3ea93e6a}

The server employs a **carefully orchestrated middleware pipeline** that processes requests in specific order:

1. **Static Asset Serving** - Fast path for pre-built resources
2. **Health Monitoring** - Unobstructed monitoring endpoints
3. **Structured Logging** - Request/response tracking and metrics
4. **Authentication** - Session management and user context
5. **API Routes** - Business logic endpoints with bearer token validation
6. **Angular SSR** - Universal rendering for all remaining routes

### Selective Authentication {#h_86619c2213}

The server implements selective authentication using Auth0/Authelia:

**Configuration Location**: `apps/lfx-one/src/server/server.ts`

Key features:

- **Selective Authentication**: `authRequired: false` allows custom middleware control
- **Custom Login Handler**: Disabled default login route for custom implementation
- **Protected Routes Middleware**: Replaces global auth requirement with selective protection

```typescript
// Authentication configuration
const authConfig: ConfigParams = {
  authRequired: false, // Selective authentication
  auth0Logout: true,
  routes: {
    login: false, // Custom login handler
  },
  // ... other configuration
};

app.use(auth(authConfig));
app.use(protectedRoutesMiddleware); // Selective route protection
```

### API Authentication Strategy {#h_0f7b607116}

API endpoints use **dual authentication modes**:

- **Session-based** for browser requests from authenticated users
- **Bearer token** for programmatic API access and service-to-service communication

This hybrid approach supports both interactive user sessions and automated system integrations.

## 🔄 Server-Side Rendering Integration {#h_2ac916a4e2}

### Authentication Context Injection {#h_d801d96f98}

The SSR integration represents the **fallback handler** in the middleware chain, ensuring:

- **Universal application rendering** for all non-API routes
- **Authentication context injection** making user state available during SSR
- **Comprehensive error handling** with appropriate HTTP status codes
- **SEO optimization** through server-side content generation

Angular’s `AngularNodeAppEngine` receives the complete request context, including user authentication state, enabling fully personalized server-side rendering.

### Error Handling Strategy {#h_3433544700}

The server implements **graceful degradation** for rendering errors:

- **404 Not Found**: Proper HTTP status for missing routes
- **401 Unauthorized**: Authentication-required responses
- **500 Internal Server Error**: Comprehensive error logging with fallback responses

## 🚀 Production Deployment Architecture {#h_8447144e71}

### Process Management Strategy {#h_dff474c71b}

The server supports **multiple deployment scenarios** through environment detection:

- **Development Mode**: Integrates with Angular CLI dev server for hot module replacement
- **Production Mode**: Runs as standalone Node.js application with PM2 process management
- **Build Integration**: Provides request handler for Angular CLI build processes

```typescript
// Environment detection enables seamless deployment
const isPM2 = process.env['PM2'] === 'true';
const isMain = isMainModule(import.meta.url);
```

This strategy eliminates the need for separate server configurations across environments.

### Key Architectural Decisions and Trade-offs {#h_a2ef3c9e01}

#### 1. Hybrid Authentication Model {#h_c8120e2c20}

**Decision**: Implement both session-based and bearer token authentication  
**Trade-offs**:

- ✅ **Benefits**: Supports both browser users and API integrations seamlessly
- ⚠️ **Complexity**: Requires maintaining two authentication paths
- 🎯 **Rationale**: Enables flexible integration patterns while maintaining security

#### 2. Middleware Pipeline Ordering {#h_8f0c5c7a55}

**Decision**: Static assets → Health → Logging → Auth → API → SSR  
**Trade-offs**:

- ✅ **Benefits**: Optimal performance with fast static asset serving
- ✅ **Benefits**: Unobstructed health monitoring for production systems
- ⚠️ **Complexity**: Pipeline order is critical for correct functionality

#### 3. Angular Universal Integration {#h_aeb4d0841e}

**Decision**: Use Angular’s built-in SSR engine rather than custom solution  
**Trade-offs**:

- ✅ **Benefits**: Official Angular support with automatic optimizations
- ✅ **Benefits**: Seamless integration with Angular CLI development workflow
- ⚠️ **Vendor Lock-in**: Tightly coupled to Angular ecosystem

#### 4. Pino Logging Choice {#h_cd70dd192e}

**Decision**: Structured JSON logging over traditional text logs  
**Trade-offs**:

- ✅ **Benefits**: High performance, structured queries, security redaction
- ⚠️ **Learning Curve**: Requires JSON log analysis tools for development debugging

## 📡 OpenTelemetry Tracing {#h_968902f4da}

### Overview {#h_db2b4f9916}

The server supports distributed tracing via OpenTelemetry. Tracing is **opt-in** — it is only enabled when `OTEL_EXPORTER_OTLP_ENDPOINT` is set. The instrumentation is loaded before the application via Node.js `--import` flag in `otel.mjs`.

### Configuration {#h_e11cfa3306}

| Variable | Default | Description |
| --- | --- | --- |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | _(unset — tracing disabled)_ | OTLP collector endpoint (e.g., `http://localhost:4318`) |
| `OTEL_SERVICE_NAME` | `lfx-self-serve` | Service name reported in traces |
| `OTEL_TRACES_SAMPLER` | `parentbased_always_on` | Sampler strategy: `always_on`, `always_off`, `traceidratio`, `parentbased_always_on`, `parentbased_always_off`, `parentbased_traceidratio` |
| `OTEL_TRACES_SAMPLER_ARG` | `1.0` | Sampling ratio (0.0–1.0), clamped and validated |
| `OTEL_LOG_LEVEL` | `info` | Diagnostic log level: `none`, `error`, `warn`, `info`, `debug`, `verbose`, `all` |
| `APP_VERSION` | `development` | Reported as `service.version` in traces |

### Instrumentations {#h_88975f5b8e}

- **HTTP** — traces incoming requests (excludes `/livez`, `/readyz`, `/.well-known`)
- **Express** — traces Express route and middleware execution
- **Undici** — traces outgoing `fetch()` requests with header propagation

### Architecture {#h_562bcc3d15}

```text
Node.js startup
  └─ --import ./otel.mjs          # Loaded before application code
      ├─ Checks OTEL_EXPORTER_OTLP_ENDPOINT
      ├─ Configures exporter, sampler, propagators
      ├─ Registers HTTP, Express, Undici instrumentations
      └─ Starts NodeSDK
          └─ server.ts (application code loads with tracing active)
```

## 📁 Modular Architecture {#h_07885788ab}

### Server Organization Strategy {#h_2175aec37d}

The server follows a **domain-driven structure** that separates concerns:

- **server.ts** - Core application bootstrap and middleware orchestration
- **middleware/** - Reusable cross-cutting concerns (auth, logging, error handling)
- **routes/** - Domain-specific API endpoint handlers (projects, meetings)
- **services/** - Business logic and external integrations (AI, microservices)

This organization enables **independent testing** and **scalable development** as the application grows.

### Environment Configuration {#h_23619b7659}

The server uses **environment-aware configuration** supporting development, staging, and production deployment patterns with sensible defaults for local development.
