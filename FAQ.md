# FAQ

## General

**Q: What is MCP Conduit?**
A: A transparent proxy that sits between AI agents and MCP servers, adding caching, auth, rate limiting, guardrails, and observability.

**Q: Does it modify my MCP servers?**
A: No. It's a transparent proxy: your servers don't need any changes.

**Q: What MCP transports are supported?**
A: HTTP (Streamable HTTP) and stdio (child process). SSE passthrough is supported for streaming responses.

## Setup

**Q: What's the minimum config needed?**
A: Just a server entry:
```yaml
servers:
  - id: my-server
    url: http://localhost:3000/mcp
    cache: { default_ttl: 300 }
```

**Q: How do I proxy a stdio MCP server?**
```yaml
servers:
  - id: filesystem
    transport: stdio
    command: npx
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]
    cache: { default_ttl: 60 }
```

**Q: How do I get config autocompletion in VS Code?**
Add this as the first line of your YAML:
```yaml
# yaml-language-server: $schema=conduit.schema.json
```

## Production

**Q: Is it production-ready?**
A: Yes. 1341 tests, security audit (SSRF protection, CSRF, constant-time auth), graceful shutdown, Docker/K8s support.

**Q: How do I secure the admin API?**
Set `CONDUIT_ADMIN_KEY` env var or `admin.key` in config. All admin endpoints require `Authorization: Bearer <key>`.

**Q: Can I run multiple instances?**
A: Yes. Use Redis for rate limiting (`rate_limits.backend: redis`) and L2 cache (`cache.l2.enabled: true`) to share state across instances.

**Q: What happens if the backend goes down?**
A: Circuit breakers trip after N failures, rejecting new requests instantly. When the backend recovers, the circuit closes automatically.

## Windows

**Q: Does it work on Windows?**
A: Yes, since v1.1.0. Child process spawn uses `shell:true` for `.cmd` resolution, process termination uses `TerminateProcess`, and `SIGHUP` is replaced by `POST /conduit/config/reload`.

**Q: Hot-reload on Windows?**
A: `SIGHUP` doesn't exist on Windows. Use the admin API instead:
```bash
curl -X POST http://localhost:8080/conduit/config/reload -H "X-Conduit-Admin: true"
```

## Performance

**Q: What's the overhead?**
A: ~0.02ms per request. Cache hits serve at 46K+ RPS. With all features enabled: 111K+ RPS.

**Q: Is it faster than Go-based gateways?**
A: Raw overhead is slightly higher (0.02ms vs 0.011ms for Bifrost). But with caching, we match or exceed Go gateways in throughput.
