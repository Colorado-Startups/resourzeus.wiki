# 🔌 Dual MCP & Verification

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  PUB["Public /mcp Worker"] --> REG["Official MCP Registry v1.0.0"]
  PUB --> CLAUDE["Claude Directory (In Review)"]
  LOC["Local Builder MCP"] --> ZIP["8-Client Stored ZIP + SKILL.md"]
```

| Surface | Transport | Tools | Verification |
| --- | --- | --- | --- |
| **Public `/mcp`** | Stateless Streamable HTTP (`2026-07-28`..`2024-11-05`) | `search_resources`, `guided_path`, `by_category`, `by_region`, `resource_details`, `directory_coverage` | `server.json` Cosign OIDC, `.claude-plugin/`, 8-client Setup ZIP |
| **Local Builder MCP** | CLI `stdio` + loopback `127.0.0.1` | `inspect_atlas_gaps`, `propose_resource`, `run_harvester`, `audit_freshness`, `stage_pr`, `sync_mcp_clients` | JSON-RPC conformance + click-approved PR staging |

Back to [Home](Home) · [Board #41](https://github.com/orgs/Colorado-Startups/projects/41)
