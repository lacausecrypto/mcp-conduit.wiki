# Plugin Development

## Overview

Conduit plugins hook into the request pipeline at 5 points. Each hook receives a mutable context and can either modify it, let the pipeline continue, or short-circuit with a custom response.

## Hook Points

| Hook | When | Use case |
|------|------|----------|
| `before:request` | Before authentication | Request logging, custom auth, IP filtering |
| `after:auth` | After successful auth | Identity enrichment, audit logging |
| `before:cache` | Before cache lookup | Custom cache bypass logic |
| `after:upstream` | After backend response | Response transformation, metrics |
| `before:response` | Before sending response | Response headers, final transforms |

## Plugin Interface

```typescript
// my-plugin.ts
import type { ConduitPlugin } from 'mcp-conduit/plugins/types';

const plugin: ConduitPlugin = {
  name: 'my-plugin',

  hooks: {
    'before:request': async (ctx) => {
      // Access request context
      console.log(`Request from ${ctx.clientId} to ${ctx.serverId}`);

      // Modify shared metadata (available in all subsequent hooks)
      ctx.metadata['startTime'] = Date.now();

      // Add custom headers to upstream request
      ctx.extraHeaders['X-Custom-Header'] = 'value';

      // Return nothing to continue pipeline
    },

    'after:upstream': async (ctx) => {
      const elapsed = Date.now() - (ctx.metadata['startTime'] as number);
      console.log(`Upstream responded in ${elapsed}ms`);
    },
  },

  // Optional lifecycle methods
  async initialize() {
    console.log('Plugin initialized');
  },

  async shutdown() {
    console.log('Plugin shutting down');
  },
};

export default plugin;
```

## Short-Circuiting

Return a `response` to stop the pipeline and send a custom response:

```typescript
'before:request': async (ctx) => {
  if (ctx.clientId === 'blocked-user') {
    return {
      response: {
        body: { jsonrpc: '2.0', id: null, error: { code: -32000, message: 'Blocked' } },
      },
    };
  }
}
```

## Factory Function

For plugins that need configuration:

```typescript
export function createPlugin(config: { logLevel: string }) {
  return {
    name: 'configurable-plugin',
    hooks: {
      'before:request': async (ctx) => {
        if (config.logLevel === 'debug') {
          console.log('Debug:', ctx.method, ctx.toolName);
        }
      },
    },
  };
}
```

## Registration in Config

```yaml
plugins:
  - name: "my-plugin"
    path: "./plugins/my-plugin.js"
    hooks: ["before:request", "after:upstream"]
    config:
      logLevel: "debug"
```

## Safety

- Plugin errors are caught and logged — they never crash the pipeline
- Hooks run sequentially in config order
- Only specified hooks are executed (filtered by config)
- Plugin paths are restricted (no system directories, no path traversal)
