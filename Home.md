# Resourzeus Visual Wiki

```mermaid
flowchart LR
  PACK["Topic Pack<br/>(Startups · Investors · Sponsors · Custom)"] --> CORE["Pure TS Core<br/>(16 Safety Gates + Atlas Engine)"]
  CORE --> CDN["Cloudflare Static Assets<br/>(Unlimited $0 CDN + <= 15 KB JS)"]
  CORE --> MCP["Stateless /mcp Worker<br/>(Dual-Spec MCP + 6 Annotated Tools)"]
  MCP --> AI["Approved AI Clients<br/>(@colorado-startups/character-kit Registry + Setup ZIP)"]
```

| Metric | Target / Live Value | Status |
| --- | --- | --- |
| Runtime Dependencies | `1` npm package (`@colorado-startups/character-kit` on `Node >= 24`) | Enforced |
| Safety Gates | `16 / 16` deterministic self-tests | Enforced |
| Buyer Monthly Edge Cost | `$0` (Static Assets + Free `/mcp` + GitHub Actions) | Live (`resourzeus.coloradostartups.org`) |
| Free Linux Desktop | [`v1.0.0`](https://github.com/Colorado-Startups/resourzeus/releases/tag/v1.0.0) (`.AppImage`, `.deb`, `SHA256SUMS`) | Published |
| Claude MCP Directory | `https://resourzeus.coloradostartups.org/mcp` | Custom domain (`1.0.1`, `0` annotation warnings) |

- [Architecture](Architecture.md)
- [Atlas Mastery Gamification](Atlas-Mastery.md)
- [Dual MCP Verification](MCP-Verification.md)
- [Project Board #41](https://github.com/orgs/Colorado-Startups/projects/41)
- [Issues](https://github.com/Colorado-Startups/resourzeus/issues)

## Canonical Character Art (Brand Decision 141)

| Asset | Canonical Source |
| --- | --- |
| Portrait (`512x512` Web) | ![Resourzeus](https://coloradostartups.org/art/avatars/resourzeus.png) ([`coloradostartups.org/art/avatars/resourzeus.png`](https://coloradostartups.org/art/avatars/resourzeus.png)) |
| Master (`1024x1024` PNG) | [`character-kit/avatars/resourzeus-1024.png`](https://github.com/Colorado-Startups/character-kit/blob/main/avatars/resourzeus-1024.png) |
| Wide Brand Card (`1280x640`) | [`brand/dist/social/resourzeus.jpg`](https://github.com/Colorado-Startups/brand/blob/main/dist/social/resourzeus.jpg) |

**Sync rule:** `Colorado-Startups/brand` owns wide cards, keeper stills, and Rive scenes; `Colorado-Startups/character-kit` owns `512`/`1024` gold-octagon avatars and SHA-256 `avatars/manifest.json`. Replaced placeholder Linux icons in `desktop/src-tauri/icons/*` with the canonical armored lightning-staff Resourzeus gold-octagon avatar (`resourzeus#30`).
