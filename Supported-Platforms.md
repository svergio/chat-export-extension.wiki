# Supported platforms

Shipped in extension **v1.7+** (export bar + MCP when server connected).

| Platform | Hosts | Export | MCP ops | Notes |
|----------|-------|--------|---------|-------|
| **ChatGPT** | `chatgpt.com` | MD/YAML/JSON/HTML/PDF | List, get, export, create, send, delete | Projects on ChatGPT where UI exposes them |
| **Grok** | `grok.com` | same | same | Separate from X Grok |
| **X Grok** | `x.com/i/grok`, `twitter.com/i/grok` | same | Hybrid: UI create more reliable than some `ops.create` paths | Post drawer `GrokDrawer` for thread analysis |
| **GitHub Copilot** | `github.com/copilot*` | same | same | Not full `github.com`; web composer only |
| **Claude** | `claude.ai` | same | same | Projects/artifacts DOM-specific |

## Not in this stack (yet)

Gemini, DeepSeek, Perplexity, and other hosts listed in the workspace `platforms.md` roadmap — P1/P2; not enabled in the default build.

## Two browsers

The server supports **two Chrome profiles** (two extension connections). Bind with `browsers_bind` or enroll a second `ceb_` token in the dashboard **Browsers** page. Each profile gets its own job lane.

## Known fragile areas (see FAQ)

- Grok / X Grok: chatId after file attach or focused mode.
- X Grok: submit after cache wipe (`HOST_ERROR: Grok X submit failed`).
- Copilot: non-default model picker flakiness.
- ChatGPT: send while a prior reply is still streaming.
