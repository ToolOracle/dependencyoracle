# 🔗 dependencyOracle

> **Status (2026-12-10): on hold.** The tools of this server currently answer `tool_unavailable` (only the health check responds); they are not available for use and are not sold. The endpoint below is kept for reference. Current tool classes (FREE / PAID / HOLD): https://tooloracle.io/.well-known/x402.json (`routes[].commercial_class`)

**DORA Execution MCP Server** — 10 tools | Part of [ToolOracle](https://tooloracle.io)

![Tools](https://img.shields.io/badge/MCP_Tools-10-10B898?style=flat-square)
![Status](https://img.shields.io/badge/Status-On_hold-9E9E9E?style=flat-square)
![Bus](https://img.shields.io/badge/Oracle_Bus-Connected-00C853?style=flat-square)

## Quick Connect (on hold: tools answer `tool_unavailable`)

```bash
# Claude Desktop / Cursor / Windsurf
npx -y mcp-remote https://tooloracle.io/dependency/mcp/
```

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "dependencyoracle": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tooloracle.io/dependency/mcp/"]
    }
  }
}
```

## Tools (10)

| Tool | Description |
|------|-------------|
| `register_asset` | Register an ICT asset (application, database, server, etc.) — Art. 8. |
| `register_function` | Register an ICT-supported business function — Art. 8. |
| `map_dependency` | Create a dependency link between two entities. |
| `dependency_graph` | Get dependency tree for an entity — upstream/downstream. |
| `blast_radius` | Calculate blast radius — what breaks if this entity fails. |
| `spof_analysis` | Detect Single Points of Failure without redundancy. |
| `criticality_score` | Calculate criticality score based on dependencies, classification, redundancy. |
| `asset_inventory` | Full ICT asset inventory with classification and filters. |
| `impact_simulation` | Simulate outage — cascade impact of entity failure. |
| `health_check` | Server status. |

## Pricing

Not available while on hold (no free tier, no paid tier). ToolOracle's paid endpoints (x402-v2, USDC on Base) are listed at https://tooloracle.io/.well-known/x402.

## Part of ToolOracle

dependencyOracle is one of **42 specialized MCP servers** in the [ToolOracle](https://tooloracle.io) ecosystem.

### DORA Coverage

**Related Oracles:**
- [FeedOracle](https://feedoracle.io) — Evidence-grade compliance data infrastructure
- [ToolOracle](https://tooloracle.io) — MCP server platform

## Links

- 🌐 Endpoint (on hold): `https://tooloracle.io/dependency/mcp/`
- 📚 Docs: [tooloracle.io/docs](https://tooloracle.io/docs)
- 🏠 Platform: [tooloracle.io](https://tooloracle.io)

---

*Built by [FeedOracle](https://feedoracle.io) — Evidence by Design*
