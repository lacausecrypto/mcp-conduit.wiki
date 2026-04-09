# Getting Started

Get Conduit running in 60 seconds.

## Prerequisites

- Node.js >= 22 ([download](https://nodejs.org/))
- An MCP server to proxy (HTTP endpoint or stdio binary)

## Option 1: Interactive Setup (Recommended)

```bash
npx conduit init   # answers 5 questions, generates conduit.config.yml
npx conduit        # starts the gateway
```

The wizard asks for your server URL (or stdio command), port, auth, and admin key. It writes a ready-to-use `conduit.config.yml`.

## Option 2: Manual Setup

Create `conduit.config.yml` in your project root:

```yaml
servers:
  - id: my-server
    url: http://localhost:3000/mcp
    cache:
      default_ttl: 300
```

Then:

```bash
npx conduit
```

That's it. The gateway starts on port 8080 with sensible defaults for everything else.

## Option 3: Docker

```bash
docker run -p 8080:8080 \
  -v ./conduit.config.yml:/app/conduit.config.yml \
  ghcr.io/lacausecrypto/mcp-conduit
```

## Verify It Works

```bash
# Health check
curl http://localhost:8080/conduit/health

# List tools through the gateway
curl -X POST http://localhost:8080/mcp/my-server \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'

# Open the dashboard
open http://localhost:8080/conduit/dashboard
```

## Stdio Servers

To proxy a local MCP binary (no HTTP server needed):

```yaml
servers:
  - id: filesystem
    transport: stdio
    command: npx
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]
    cache:
      default_ttl: 60
```

Works on Linux, macOS, and Windows.

## CLI Reference

```bash
npx conduit              # start the gateway
npx conduit init         # interactive config wizard
npx conduit --help       # show all commands
```

## Next Steps

- [Configuration Reference](Configuration-Reference): every config field documented
- [Security Guide](Security-Guide): harden for production
- [Plugin Development](Plugin-Development): extend the gateway
- [Benchmarks](Benchmarks): performance numbers
