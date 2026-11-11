# Dashboard and security

## Dashboard

URL: `http://127.0.0.1:8765/dashboard/` (static build from [chat-export-dashboard](https://github.com/svergio/chat-export-dashboard)).

| Section | Purpose |
|---------|---------|
| **Overview** | Server health, MCP tool stats, resource use |
| **Browsers** | Connected profiles, `ceb_` enrollment |
| **Queues** | Job lanes (`queued`, `running`, `done`, …) |
| **Cache** | Temp chat cache entries |
| **Logs** | Tail of `server.log` with level filter |

Admin login uses a server-side session (not your `cem_` MCP key). Configure credentials via server env / config — see server `SECURITY.md`.

Themes: dark/light/auto and **eight** provider **skins** (ChatGPT, Grok, Grok-X, Copilot, Claude, Qwen, DeepSeek, Perplexity — match extension popup).

## Security model (local-first)

| Asset | Scope |
|-------|--------|
| `cem_*` | MCP API on localhost only |
| `ceb_*` | One browser profile gateway |
| Chat content | Stays in your browser + `~/.chat-export` exports/DB |
| Delete | Off unless `allowDestructive` + `confirm: true` |

No telemetry, no cloud relay. Audit log appends MCP/RPC events locally (`audit.log`).

## Hardening checklist

- Keep `keys.json` mode `600`; rotate keys after sharing a machine.
- Do not expose port `8765` beyond loopback.
- Review Dependabot PRs (notably **zod 3→4** for MCP SDK).
- Read module `SECURITY.md` in each repo.

Full audit notes: workspace `docs/security-audit.md` (reference copy in monorepo).
