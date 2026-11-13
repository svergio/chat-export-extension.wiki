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

Themes: dark/light/auto and **twelve** provider **skins** (ChatGPT, Grok, Grok-X, Copilot, Claude, Qwen, DeepSeek, Perplexity, Kimi, Z.ai, MiniMax, JanitorAI — match extension popup).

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

Detailed threat notes: [server SECURITY.md](https://github.com/svergio/chat-export-server/blob/main/SECURITY.md).

## Two-Tier ToS and `LEGAL.md` Compliance

To protect users from accidental account flags on provider platforms, the stack separates consent into two explicit tiers (see `LEGAL.md` in each repository):

1. **Tier 1 — General Legal / Account Ban Risk ToS:** Required for baseline extension use (manual DOM/API chat export). Clarifies that the software is provided "as is" and that automated or bulk export may violate provider Terms of Service.
2. **Tier 2 — Advanced MCP Mode ToS:** Required before activating the WebSocket server bridge (`serverOn`) or enabling MCP automation gates (`allowCreate`, `allowProjects`, `allowDestructive`). Warns that programmatic prompting (`chat_ask`, `chats_send`) and batch operations run through your live browser session and carry elevated account suspension risk.

## Deployment, Local LLM Guides, and MCP Listings

- [Native, Docker, and Kubernetes Deployment](Native-and-Kubernetes-Deployment) — macOS `launchd`, Linux `systemd --user`, Windows Task Scheduler / NSSM / PM2, Docker/Colima, and Kubernetes (`deploy/k8s` + loopback port-forward).
- [Optional use case: local LLM + Bonsai-27B](Local-LLM-Bonsai-27B-Guide) — example of driving the MCP web providers from an **external** local MCP client.
- Verified listings: [MCP Servers (`mcpservers.org`)](https://mcpservers.org/ru/) and [Glama (`svergio/chat-export-server`)](https://glama.ai/mcp/servers/svergio/chat-export-server).
