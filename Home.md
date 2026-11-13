# Chat Export Wiki

Open stack for **owning your LLM chats**: Chrome extension (manual export), local MCP server (`127.0.0.1:8765`), optional admin dashboard.

## Standalone product

Chat Export ships as **three public repos** (extension, server, dashboard). Deploy **natively** (macOS / Linux / Windows), with **Docker**, or on **Kubernetes** (`deploy/k8s`). Browser ops go through the **MV3 extension** in your Chrome profile over a local WebSocket bridge.

## Who it’s for / MCP clients

Chat Export is for archiving and automating **web** chat UIs you already use. Wire the local MCP server to clients you choose — no agent runtime is bundled:

| Client | Role |
|--------|------|
| **Cursor** | IDE agent + MCP (Chrome extension + MCP; marketplace listing pending approval) |
| **Claude Desktop** | Anthropic MCP client (extension submission in progress) |
| **LangChain** | Orchestrate a local OpenAI-compatible model that calls Chat Export tools |
| **Other** | Any Streamable HTTP MCP client at `http://127.0.0.1:8765/mcp` |

## Use cases

Practical patterns for the extension + local MCP bridge: **[Use cases](Use-Cases)** · [RU](Use-Cases-RU). Optional: [local LLM as MCP client](Local-LLM-Bonsai-27B-Guide).

| Page | Language |
|------|----------|
| [Architecture](Architecture) | EN |
| [Архитектура](Architecture-RU) | RU |
| [Export formats (text semantics)](Export-Formats) | EN |
| [Форматы экспорта (семантика текста)](Export-Formats-RU) | RU |
| [Use cases](Use-Cases) | EN |
| [Сценарии использования](Use-Cases-RU) | RU |
| [Installation and Quickstart](Installation-and-Quickstart) | EN |
| [Установка и быстрый старт](Installation-and-Quickstart-RU) | RU |
| [Native, Docker, and Kubernetes Deployment](Native-and-Kubernetes-Deployment) | EN |
| [Нативный деплой, Docker и Kubernetes](Native-and-Kubernetes-Deployment-RU) | RU |
| [Local LLM via LangChain (guide)](Local-LLM-Bonsai-27B-Guide) | EN |
| [Локальная LLM через LangChain (гайд)](Local-LLM-Bonsai-27B-Guide-RU) | RU |
| [MCP tools and profiles](MCP-Tools-and-Profiles) | EN |
| [MCP: инструменты и профили](MCP-Tools-and-Profiles-RU) | RU |
| [Supported platforms](Supported-Platforms) | EN |
| [Поддерживаемые платформы](Supported-Platforms-RU) | RU |
| [Saving and Shift modes (v2.0.6)](Saving-and-Shift-Modes) | EN |
| [Сохранение и Shift (v2.0.6)](Saving-and-Shift-Modes-RU) | RU |
| Provider galleries ([ChatGPT](Provider-ChatGPT), [Grok](Provider-Grok), [X Grok](Provider-X-Grok), [Claude](Provider-Claude), [Copilot](Provider-GitHub-Copilot), [Qwen](Provider-Qwen), [DeepSeek](Provider-DeepSeek), [Perplexity](Provider-Perplexity), [Kimi](Provider-Kimi), [Z.ai](Provider-Zai), [MiniMax](Provider-MiniMax), [JanitorAI](Provider-JanitorAI)) | EN |
| Галереи провайдеров ([RU index](Supported-Platforms-RU#галереи-провайдеров-209)) | RU |
| [Dashboard and security](Dashboard-and-Security) | EN |
| [Дашборд и безопасность](Dashboard-and-Security-RU) | RU |
| [FAQ and troubleshooting](FAQ-and-Troubleshooting) | EN |
| [FAQ и решение проблем](FAQ-and-Troubleshooting-RU) | RU |
| [Contributing](Contributing) | EN |
| [Участие в разработке](Contributing-RU) | RU |

**Repos:** [extension](https://github.com/svergio/chat-export-extension) · [server](https://github.com/svergio/chat-export-server) · [dashboard](https://github.com/svergio/chat-export-dashboard)

**MCP Registries:** [![MCP Servers](https://img.shields.io/badge/MCP_Servers-listed-2563eb)](https://mcpservers.org/ru/) · [![Glama MCP score](https://glama.ai/mcp/servers/svergio/chat-export-server/badges/score.svg)](https://glama.ai/mcp/servers/svergio/chat-export-server) · [![Chat Export MCP on mcprush](https://mcprush.com/badge/chat-export-mcp/score.svg)](https://mcprush.com/to/chat-export-mcp?ref=badge)

Listed on [Mcprush](https://mcprush.com/svergio/chat-export-mcp).

**Legal & Two-Tier ToS:** Using this stack is subject to a two-tier Terms of Service enforced in the extension and server (`LEGAL.md` in each repository):
1. **General Legal / Account Ban Risk ToS** — user-initiated export and local archival; you remain solely responsible for compliance with each AI provider's Terms of Service and account safety.
2. **Advanced MCP Mode ToS** — explicit opt-in required before enabling WebSocket bridge/automation (`chat_ask`, `chats_create`, `chats_send`, `chats_delete`); automated DOM/API actions carry heightened provider rate-limit or account suspension risk.

**Support:** [DonationAlerts](https://www.donationalerts.com/r/svwergio_mel)
