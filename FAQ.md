# FAQ

## General

**Q: What is MCP Conduit?**
A transparent proxy between AI agents and MCP servers. Adds caching, auth, rate limiting, guardrails, and observability. No changes to your existing servers.

**Q: Does it modify my MCP servers?**
No. Fully transparent. Your servers see normal MCP requests.

**Q: What MCP transports are supported?**
HTTP (Streamable HTTP) and stdio (child process). SSE passthrough for streaming responses.

**Q: What platforms are supported?**
Linux, macOS, and Windows (since v1.1.0). Tested in CI on all three.

## Setup

**Q: How fast can I get started?**
60 seconds:
```bash
npx conduit init   # interactive wizard
npx conduit        # start
```

**Q: What's the minimum config?**
```yaml
servers:
  - id: my-server
    url: http://localhost:3000/mcp
    cache:
      default_ttl: 300
```

**Q: How do I proxy a stdio MCP server?**
```yaml
servers:
  - id: filesystem
    transport: stdio
    command: npx
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]
    cache:
      default_ttl: 60
```

**Q: How do I get config autocompletion in VS Code?**
Add this as the first line of your YAML:
```yaml
# yaml-language-server: $schema=conduit.schema.json
```

## Windows

**Q: Does it work on Windows?**
Yes, since v1.1.0. Child process spawn uses `shell:true` for `.cmd` resolution, process termination uses `TerminateProcess`, and `SIGHUP` is replaced by `POST /conduit/config/reload`.

**Q: How do I hot-reload config on Windows?**
`SIGHUP` doesn't exist on Windows. Use the admin API:
```bash
curl -X POST http://localhost:8080/conduit/config/reload -H "X-Conduit-Admin: true"
```

## Production

**Q: Is it production-ready?**
Yes. 1341 tests across 70 files, security hardened (SSRF, CSRF, constant-time auth), graceful shutdown, Docker/K8s ready.

**Q: How do I secure the admin API?**
Set `CONDUIT_ADMIN_KEY` env var. All admin endpoints then require `Authorization: Bearer <key>`. The dashboard remains accessible without auth (it contains no secrets).

**Q: Can I run multiple instances?**
Yes. Use Redis for rate limiting (`rate_limits.backend: redis`) and L2 cache (`cache.l2.enabled: true`) to share state.

**Q: What happens if a backend goes down?**
Circuit breakers trip after N failures, rejecting requests instantly. When the backend recovers, the circuit closes automatically.

## Performance

**Q: What's the overhead?**
0.02ms per request. Cache hits serve at 46K+ RPS. With all features enabled (auth + plugins + rate limit + cache): 111K+ RPS.

**Q: Is it faster than Go gateways?**
Raw overhead is slightly higher (0.02ms vs 0.011ms for Bifrost). But most requests are cache hits, where we deliver 46K-64K RPS. In practice, caching dominates.

**Q: Can I see the benchmark numbers?**
```bash
npm run benchmark         # full 24-scenario suite
npm run benchmark:quick   # 3-second smoke test
```
