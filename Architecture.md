# 🏗️ Architecture

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  YAML["data/resources/**/*.yaml"] --> PARSE["yaml.ts + safety.ts"]
  PACK["taxonomy.json + resourzeus.config.yaml"] --> SCHEMA["schema.ts + atlas.ts"]
  PARSE & SCHEMA --> BUNDLE["bundle.ts -> dist/public/"]
  BUNDLE --> ASSETS["Cloudflare Workers Static Assets<br/>($0 Unlimited Bandwidth)"]
  BUNDLE --> WORKER["Stateless /mcp Worker<br/>(run_worker_first: /mcp)"]
```

| Package | Role | Key Exports / Gates |
| --- | --- | --- |
| `packages/core` | YAML parser, 16 safety gates, Atlas HUD, static builder | `packages/core/cli.ts`, `safety.ts`, `atlas.ts` |
| `packages/mcp-builder` | Local `stdio` + loopback `127.0.0.1` curation server | `6` tools + explicit click-approved `stage_pr` |
| `packages/mcp-bundle` | 8-client stored ZIP generator + `.agents/SKILL.md` | Enforces `ai_recommend` client allowlist |
| `worker/` | Stateless Streamable HTTP `/mcp` + weekly cron | Negotiates `2026-07-28` down to `2024-11-05` |
| `desktop/` | Apache-2.0 Tauri 2 shell (Ubuntu 22.04 `.AppImage` / `.deb`) | `< 15 KB` JS, strict CSP, WCAG toggles |

Back to [Home](Home) · [Board #41](https://github.com/orgs/Colorado-Startups/projects/41)
