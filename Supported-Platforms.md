# Supported platforms

Shipped in the extension (**twelve** web providers: `chatgpt`, `grok`, `grok-x`, `copilot`, `claude`, `qwen`, `deepseek`, `perplexity`, `kimi`, `zai`, `minimax`, `janitorai`). MCP / protocol covers **eleven** ids — **JanitorAI** is extension export-bar only. No Gemini in this stack.

## Provider UI galleries (screenshots + GIF)

| Platform | Wiki page |
|----------|-----------|
| ChatGPT | [Provider-ChatGPT](Provider-ChatGPT) |
| Grok | [Provider-Grok](Provider-Grok) |
| X Grok | [Provider-X-Grok](Provider-X-Grok) |
| Claude | [Provider-Claude](Provider-Claude) |
| GitHub Copilot | [Provider-GitHub-Copilot](Provider-GitHub-Copilot) |
| Qwen | [Provider-Qwen](Provider-Qwen) |
| DeepSeek | [Provider-DeepSeek](Provider-DeepSeek) |
| Perplexity | [Provider-Perplexity](Provider-Perplexity) |
| Kimi | [Provider-Kimi](Provider-Kimi) |
| Z.ai | [Provider-Zai](Provider-Zai) |
| MiniMax | [Provider-MiniMax](Provider-MiniMax) |
| JanitorAI | [Provider-JanitorAI](Provider-JanitorAI) |

Saving: [Saving and Shift modes](Saving-and-Shift-Modes).

| Platform (`id`) | Status | Hosts | Export | MCP ops | Notes |
|-----------------|--------|-------|--------|---------|-------|
| **ChatGPT** (`chatgpt`) | Shipped (v2.0.3+) | `chatgpt.com`, `chat.openai.com` | MD/YAML/JSON/HTML/PDF | List, get, export, create, send, delete | Projects where UI exposes them |
| **Grok** (`grok`) | Shipped (v2.0.3+) | `grok.com` | same | same | Separate from X Grok |
| **X Grok** (`grok-x`) | Shipped (v2.0.3+) | `x.com/i/grok`, `twitter.com/i/grok` | same | Hybrid: UI create more reliable than some `ops.create` paths | Post drawer `GrokDrawer` for thread analysis |
| **GitHub Copilot** (`copilot`) | Shipped (v2.0.3+) | `github.com/copilot*` | same | same | Web composer only |
| **Claude** (`claude`) | Shipped (v2.0.3+) | `claude.ai` | same | same | Projects/artifacts DOM-specific |
| **Qwen** (`qwen`) | Shipped (v2.0.3+) | `chat.qwen.ai` | same | same | Reasoning blocks in export when present |
| **DeepSeek** (`deepseek`) | Shipped (v2.0.3+) | `chat.deepseek.com` | same | same | DeepThink / search toggles in composer |
| **Perplexity** (`perplexity`) | Shipped (v2.0.3+) | `perplexity.ai`, `www.perplexity.ai` | same | same | Sources captured in export |
| **Kimi** (`kimi`) | Shipped | `kimi.com`, `www.kimi.com` | same | same | Canonical hosts (not `kimi.moonshot.cn`) |
| **Z.ai** (`zai`) | Shipped | `chat.z.ai` | same | same | Full export + MCP |
| **MiniMax** (`minimax`) | Shipped | `agent.minimax.io` | same | same | Agent UI; not Hailuo / `chat.minimaxi.com` |
| **JanitorAI** (`janitorai`) | Shipped (extension-only) | `janitorai.com`, `www.janitorai.com` | same | — | Export bar only; not in protocol / MCP |

## Roadmap (not shipped)

**Gemini** and other hosts in the maintainer `docs/platforms.md` tracker stay **out of scope** for v2 — no promise in builds or docs until a content script ships.

## Two browsers

The server supports **two Chrome profiles** (two extension connections). Bind with `browsers_bind` or enroll a second `ceb_` token in the dashboard **Browsers** page. Each profile gets its own job lane.

## Known fragile areas (see FAQ)

- Grok / X Grok: chatId after file attach or focused mode.
- X Grok: submit after cache wipe (`HOST_ERROR: Grok X submit failed`).
- Copilot: non-default model picker flakiness.
- ChatGPT: send while a prior reply is still streaming.
