# Getting Started

## Prerequisites

- Node.js >= 22
- An MCP server to proxy (HTTP or stdio)

## Install

```bash
npm install mcp-conduit
```

## Quick Setup (Interactive)

```bash
npx conduit init
```

This launches a wizard that asks:
1. Gateway port and host
2. MCP server details (URL or stdio command)
3. Authentication setup
4. Admin API key generation
5. Optional features (rate limiting, guardrails)

It generates a `conduit.config.yml` ready to use.

## Quick Setup (Manual)

Create `conduit.config.yml`:

```yaml
servers:
  - id: my-server
    url: http://localhost:3000/mcp
    cache:
      default_ttl: 300
```

That's it. Everything else has sensible defaults.

## Start

```bash
npx conduit
```

The gateway starts on port 8080. Your MCP clients can now connect to `http://localhost:8080/mcp/my-server` instead of directly to the MCP server.

## Verify

```bash
# Health check
curl http://localhost:8080/conduit/health

# List tools via the gateway
curl -X POST http://localhost:8080/mcp/my-server \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'

# Open the dashboard
open http://localhost:8080/conduit/dashboard
```

## Docker

```bash
docker run -p 8080:8080 \
  -v ./conduit.config.yml:/app/conduit.config.yml \
  ghcr.io/lacausecrypto/mcp-conduit
```

## Next Steps

- [Configuration Reference](Configuration-Reference) — full config documentation
- [Security Guide](Security-Guide) — harden for production
- [Plugin Development](Plugin-Development) — extend the gateway
