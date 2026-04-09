# Architecture

## Request Pipeline

Every MCP request flows through this pipeline:

```
Client Request
     │
     ▼
┌─────────────┐
│  Transport   │  HTTP / SSE / Batch JSON-RPC
│  (Hono)      │  Body size limit (10MB)
└──────┬──────┘
       ▼
┌─────────────┐
│  Plugins     │  Hook: before:request
│  (optional)  │  Can short-circuit with custom response
└──────┬──────┘
       ▼
┌─────────────┐
│  Auth        │  JWT (JWKS) or API Key
│              │  Constant-time comparison
└──────┬──────┘
       ▼
┌─────────────┐
│  Plugins     │  Hook: after:auth
└──────┬──────┘
       ▼
┌─────────────┐
│  ACL         │  Wildcard pattern matching
│              │  Per-client, per-server, per-tool
└──────┬──────┘
       ▼
┌─────────────┐
│  Guardrails  │  Rule-based tool call inspection
│              │  block / alert / require_approval
└──────┬──────┘
       ▼
┌─────────────┐
│  Rate Limit  │  Client-side (pre-cache)
│  (pre-cache) │  Sliding window (memory or Redis)
└──────┬──────┘
       ▼
┌─────────────┐
│  Plugins     │  Hook: before:cache
└──────┬──────┘
       ▼
┌─────────────┐     ┌──────────┐
│  Cache L1    │────▶│ Cache L2  │  Redis (if configured)
│  (LRU)       │◀───│ (Redis)   │  L2→L1 promotion on hit
└──────┬──────┘     └──────────┘
       │ MISS
       ▼
┌─────────────┐
│  Rate Limit  │  Server-side (post-cache)
│  (post-cache)│  Only on cache miss
└──────┬──────┘
       ▼
┌─────────────┐
│  Inflight    │  Deduplication of concurrent
│  Dedup       │  identical requests
└──────┬──────┘
       ▼
┌─────────────┐     ┌──────────────┐
│  Router      │────▶│ Load Balancer │  Round-robin or least-connections
│              │     │ + Circuit     │  Per-replica circuit breakers
│              │     │   Breaker     │
└──────┬──────┘     └──────────────┘
       ▼
┌─────────────┐
│  MCP Client  │  HTTP fetch() or stdio (child process)
│  (upstream)  │  Timeout, session tracking
└──────┬──────┘
       ▼
┌─────────────┐
│  Plugins     │  Hook: after:upstream
└──────┬──────┘
       ▼
┌─────────────┐
│  Cache Write │  L1 set + L2 write-through
└──────┬──────┘
       ▼
┌─────────────┐
│  Plugins     │  Hook: before:response
└──────┬──────┘
       ▼
┌─────────────┐
│  Logger      │  SQLite + Prometheus metrics
│  + Metrics   │  Field redaction, trace ID
└──────┬──────┘
       ▼
  Client Response
```

## Module Map

```
src/
├── admin/          Admin API routes (30+ endpoints)
├── auth/           JWT + API key authentication, ACL
├── cache/          L1 LRU + L2 Redis, cache keys, policy
├── cli/            Interactive init wizard
├── config/         YAML loader, schema validation, env overrides
├── dashboard/      React SPA (single HTML file)
├── discovery/      HTTP registration, DNS SRV, reconciliation
├── gateway/        Main orchestrator + request pipeline
├── guardrails/     Rule evaluator, webhook alerts
├── observability/  Logger, SQLite store, Prometheus, OpenTelemetry, redactor
├── plugins/        Plugin loader, registry, hook execution
├── proxy/          Transport layer, MCP clients (HTTP + stdio), JSON-RPC
├── rate-limit/     Sliding window, Redis backend, queue
├── router/         Namespace, load balancing, circuit breaker, registry
└── utils/          URL validation, deep sort, sanitize, pattern matching
```

## Transport Types

| Transport | When to use | How it works |
|-----------|-------------|-------------|
| **HTTP** | MCP servers with HTTP endpoints | Standard `fetch()` with timeout |
| **Stdio** | Local MCP server binaries | `spawn()` child process, JSON-RPC over stdin/stdout |

## Platform Support

| Platform | Status | Notes |
|----------|--------|-------|
| **Linux** | Full support | Primary target, tested in CI (Ubuntu) |
| **macOS** | Full support | Tested in CI |
| **Windows** | Full support (v1.1.0+) | `shell:true` for .cmd resolution, `TerminateProcess` for cleanup, no `SIGHUP` (use API reload) |
