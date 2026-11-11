# Supported platforms

Shipped in extension **v2.0+** (export bar + MCP when server connected). **Eight** web providers; no Gemini in this stack.

| Platform | Hosts | Export | MCP ops | Notes |
|----------|-------|--------|---------|-------|
| **ChatGPT** | `chatgpt.com` | MD/YAML/JSON/HTML/PDF | List, get, export, create, send, delete | Projects where UI exposes them |
| **Grok** | `grok.com` | same | same | Separate from X Grok |
| **X Grok** | `x.com/i/grok`, `twitter.com/i/grok` | same | Hybrid: UI create more reliable than some `ops.create` paths | Post drawer `GrokDrawer` for thread analysis |
| **GitHub Copilot** | `github.com/copilot*` | same | same | Web composer only |
| **Claude** | `claude.ai` | same | same | Projects/artifacts DOM-specific |
| **Qwen** | `chat.qwen.ai` | same | same | Reasoning blocks in export when present |
| **DeepSeek** | `chat.deepseek.com` | same | same | DeepThink / search toggles in composer |
| **Perplexity** | `perplexity.ai`, `www.perplexity.ai` | same | same | Sources captured in export |

## Roadmap (not shipped)

**Gemini** and other hosts in the maintainer `docs/platforms.md` tracker stay **out of scope** for v2 — no promise in builds or docs until a content script ships.

## Two browsers

The server supports **two Chrome profiles** (two extension connections). Bind with `browsers_bind` or enroll a second `ceb_` token in the dashboard **Browsers** page. Each profile gets its own job lane.

## Known fragile areas (see FAQ)

- Grok / X Grok: chatId after file attach or focused mode.
- X Grok: submit after cache wipe (`HOST_ERROR: Grok X submit failed`).
- Copilot: non-default model picker flakiness.
- ChatGPT: send while a prior reply is still streaming.
