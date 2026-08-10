---
title: NATS Integration
description: ''
published: true
audience: everyone
service_agent: disabled
copilot: disabled
sales_agent: disabled
---
# NATS Integration {#h_cb0d6d8c52}

## 🚀 Overview {#h_209fa2cd12}

The LFX One application integrates with **NATS** (Neural Autonomic Transport System) for high-performance inter-service messaging within the LFX microservices ecosystem. NATS provides lightweight, publish-subscribe, and request-reply communication patterns for distributed systems.

## 🏗 Architecture {#h_e4d9b812b0}

### NATS Integration Pattern {#h_e3375cff18}

```text
LFX One ←→ NATS Server ←→ LFX Microservices
    ↓          ↓              ↓
  Client    Message         Project
  Requests   Broker         Services
```

### Core Components {#h_b6b93be1e5}

- **NATS Service** (`/server/services/nats.service.ts`): Core NATS client implementation
- **Project Service Integration**: Uses NATS for project slug resolution
- **Lazy Connection Management**: On-demand connection with automatic reconnection
- **Request-Reply Pattern**: Synchronous communication with timeout handling

## 🔧 Implementation Details {#h_77a9b0a3d3}

### NATS Service Configuration {#h_4454a2cafc}

```typescript
export class NatsService {
  private connection: NatsConnection | null = null;
  private connectionPromise: Promise<NatsConnection> | null = null;
  private codec = StringCodec();

  public constructor() {
    // Lazy initialization - no immediate connection
  }
}
```

### Connection Management {#h_4a077dbb23}

#### Lazy Connection Strategy {#h_71db816a27}

```typescript
private async ensureConnection(): Promise<NatsConnection> {
  // Return existing connection if valid
  if (this.connection && !this.connection.isClosed()) {
    return this.connection;
  }

  // If already connecting, wait for that connection
  if (this.connectionPromise) {
    return this.connectionPromise;
  }

  // Create new connection with thread safety
  this.connectionPromise = this.createConnection();

  try {
    this.connection = await this.connectionPromise;
    return this.connection;
  } finally {
    this.connectionPromise = null;
  }
}
```

#### Connection Configuration {#h_d53450e27f}

```typescript
private async createConnection(): Promise<NatsConnection> {
  const natsUrl = process.env['NATS_URL'] || NATS_CONFIG.DEFAULT_SERVER_URL;

  const connection = await connect({
    servers: [natsUrl],
    timeout: NATS_CONFIG.CONNECTION_TIMEOUT, // 5000ms
  });

  return connection;
}
```

## 📡 Message Subjects and Patterns {#h_3ec75cc1a3}

### Defined Subjects {#h_3e56b17bbe}

```typescript
export enum NatsSubjects {
  PROJECT_SLUG_TO_UID = 'lfx.projects-api.slug_to_uid',
}
```

### Request-Reply Pattern {#h_e768a6b6f5}

```typescript
public async getProjectIdBySlug(slug: string): Promise<ProjectSlugToIdResponse> {
  const connection = await this.ensureConnection();

  const response = await connection.request(
    NatsSubjects.PROJECT_SLUG_TO_UID,
    this.codec.encode(slug),
    { timeout: NATS_CONFIG.REQUEST_TIMEOUT } // 5000ms
  );

  const uid = this.codec.decode(response.data);

  return {
    uid: uid.trim(),
    slug,
    exists: uid.trim() !== ''
  };
}
```

## 🔗 Service Integration {#h_f8a8c31872}

### Project Service Integration {#h_fec48800db}

```typescript
export class ProjectService {
  private natsService: NatsService;

  public constructor() {
    this.natsService = new NatsService();
  }

  public async getProjectBySlug(req: Request, slug: string): Promise<Project> {
    // Use NATS to resolve project slug to ID
    const { uid, exists } = await this.natsService.getProjectIdBySlug(slug);

    if (!exists) {
      throw createApiError({
        message: 'Project not found',
        status: 404,
        code: 'PROJECT_NOT_FOUND',
      });
    }

    // Use resolved ID to fetch project details
    return this.getProjectById(req, uid);
  }
}
```

## ⚙️ Configuration {#h_f949ac7d5e}

### Environment Variables {#h_87830c1ead}

```bash
# NATS Configuration
# Internal k8s service DNS for NATS cluster
NATS_URL=nats://lfx-platform-nats.lfx.svc.cluster.local:4222
```

### NATS Configuration Constants {#h_1186049ce9}

```typescript
export const NATS_CONFIG = {
  /**
   * Default NATS server URL for Kubernetes cluster
   */
  DEFAULT_SERVER_URL: 'nats://lfx-platform-nats.lfx.svc.cluster.local:4222',

  /**
   * Connection timeout in milliseconds
   */
  CONNECTION_TIMEOUT: 5000,

  /**
   * Request timeout in milliseconds
   */
  REQUEST_TIMEOUT: 5000,
} as const;
```

## 🔐 Security and Error Handling {#h_08fe2f95a9}

### Connection Security {#h_86b3c63cab}

- **Kubernetes Service DNS**: Uses internal cluster DNS for secure communication
- **Network Policies**: Security enforced at Kubernetes network level
- **Connection Pooling**: Single connection per service instance
- **Service Mesh Integration**: Compatible with Istio/Linkerd if deployed

### Error Handling Strategy {#h_6197ed8d69}

```typescript
try {
  const response = await connection.request(subject, data, { timeout });
  return this.processResponse(response);
} catch (error) {
  // Handle timeout and no responder errors gracefully
  if (error.message.includes('timeout') || error.message.includes('503')) {
    logger.warning(undefined, 'nats_request', 'Project slug not found via NATS', { slug });
    return { exists: false, uid: '', slug };
  }

  // Re-throw connection and other critical errors
  throw error;
}
```

### Graceful Shutdown {#h_9aea42e7a9}

```typescript
public async shutdown(): Promise<void> {
  if (this.connection && !this.connection.isClosed()) {
    logger.info(undefined, 'nats_shutdown', 'Shutting down NATS connection');

    try {
      await this.connection.drain(); // Graceful shutdown
      logger.info(undefined, 'nats_shutdown', 'NATS connection closed successfully');
    } catch (error) {
      logger.error(undefined, 'nats_shutdown', 0, error);
    }
  }
  this.connection = null;
}
```

## 📊 Monitoring and Logging {#h_44ff0ace29}

### Connection Monitoring {#h_5f6740029d}

```typescript
public isConnected(): boolean {
  return this.connection !== null && !this.connection.isClosed();
}
```

### Request Logging {#h_514441991d}

```typescript
// Success logging
logger.success(undefined, 'nats_resolve_slug', startTime, { slug, project_id: uid });

// Error logging
logger.error(undefined, 'nats_resolve_slug', startTime, error, { slug });

// Connection logging
logger.info(undefined, 'nats_connect', 'Connecting to NATS server on demand', { url: natsUrl });
```

### Health Check Integration {#h_a7567b0980}

```typescript
// Readiness endpoint includes NATS status
app.get('/readyz', (req, res) => {
  const healthStatus = {
    nats: {
      connected: natsService.isConnected(),
      url: process.env['NATS_URL'] || NATS_CONFIG.DEFAULT_SERVER_URL,
    },
  };
  res.json(healthStatus);
});
```

## 🔧 Development and Troubleshooting {#h_6155092c45}

### Local Development Setup {#h_dff874740e}

Since NATS runs in the local Kubernetes cluster, the application connects directly using the Kubernetes service DNS:

```bash
# Environment configuration for local development
NATS_URL=nats://lfx-platform-nats.lfx.svc.cluster.local:4222
```

### Common Issues and Solutions {#h_48bd5590d7}

#### 1. DNS Resolution Issues {#h_9f1a2629d6}

```text
Error: getaddrinfo ENOTFOUND lfx-platform-nats.lfx.svc.cluster.local
Cause: Kubernetes DNS not accessible or service not running
Solution: Verify NATS service is deployed and accessible in cluster
```

#### 2. Connection Timeout {#h_b76d739be7}

```text
Error: Failed to connect to NATS server
Cause: NATS server not responding or network issues
Solution: Check NATS pod status and network policies
```

#### 3. Request Timeout {#h_fad16e8314}

```text
Error: Request timeout on NATS subject
Cause: No service responding to the subject or high latency
Solution: Verify target microservice deployment and health
```

## 🎯 Best Practices {#h_2aaa3b9441}

### Performance Optimization {#h_7b9c44c724}

1. **Lazy Connection**: Connect only when needed to reduce startup time
2. **Connection Reuse**: Single connection per service instance
3. **Request Timeouts**: Always use timeouts to prevent hanging requests
4. **Graceful Shutdown**: Properly drain connections on service shutdown

### Error Handling {#h_94367d72ab}

1. **Timeout Handling**: Treat timeouts as “not found” for optional data
2. **Circuit Breaking**: Implement circuit breaker for degraded service scenarios
3. **Fallback Strategies**: Provide alternative data sources when NATS is unavailable
4. **Retry Logic**: Consider exponential backoff for transient failures

### Code Quality {#h_6099a26db1}

1. **Type Safety**: Use TypeScript interfaces for message payloads
2. **Subject Constants**: Define subjects as enums to prevent typos
3. **Error Logging**: Log all NATS operations with appropriate context
4. **Unit Testing**: Mock NATS connections for comprehensive testing

## 🔗 Related Documentation {#h_0c08e37aa2}

- [Backend Architecture Overview](./README.md)
- [Project Service Integration](../../CLAUDE.md#backend-stack)
- Environment Configuration - chart values in `charts/lfx-self-serve/README.md`; deployed values in `lfx-v2-argocd` (`values/<env>/lfx-v2-ui.yaml`).
- [Microservice Proxy Service](./README.md#microservice-integration)

## 📚 External Resources {#h_ab4828c702}

- [NATS.io Documentation](https://docs.nats.io/)
- [NATS TypeScript Client](https://github.com/nats-io/nats.js)
- [NATS Request-Reply Pattern](https://docs.nats.io/nats-concepts/reqreply)
- [Kubernetes Service Discovery](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
