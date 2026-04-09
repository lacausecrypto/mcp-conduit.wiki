# Benchmarks

## Performance Summary

| Scenario | RPS | Latency (P99) |
|----------|-----|---------------|
| Cache HIT (sequential) | 46,700 | 0.03ms |
| Cache HIT (c=50) | 64,400 | 0.91ms |
| All features enabled (c=50) | 111,600 | 3.24ms |
| Stdio transport (c=10) | 354,500 | 0.06ms |
| Gateway overhead | — | 0.02ms |

## Competitive Comparison

| Gateway | Language | Overhead | Max RPS | Open Source |
|---------|----------|----------|---------|-------------|
| **MCP Conduit** | TypeScript | **0.02ms** | **60K+** | Yes (MIT) |
| Bifrost | Go | 0.011ms | 5K+ | Yes |
| TrueFoundry | TypeScript | 3-4ms | 350/vCPU | No |
| Envoy AI GW | C++/Go | 1-2ms | N/A | Yes |
| Lunar MCPX | Go | ~4ms | N/A | Yes |

## Run Benchmarks

```bash
# Full benchmark (24 scenarios, ~10s)
npm run benchmark

# Quick mode (~3s)
npm run benchmark:quick

# With JSON export
npm run benchmark:json

# Competitive analysis
npx tsx tests/benchmark/competitive-analysis.ts
```

## Methodology

- All benchmarks use in-process Hono `app.request()` (no network I/O)
- Mock MCP server responds instantly (measures gateway overhead only)
- Warmup phase before measurement
- Percentile calculation on sorted latency array
- Memory tracking via `process.memoryUsage()`
