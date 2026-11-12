# Chat Export — Wiki (RU)

Локальный стек для **своих чатов с LLM**: расширение Chrome (ручной экспорт), MCP-сервер на `127.0.0.1:8765`, опциональный дашборд.

## Автономный продукт

Три публичных репозитория (extension, server, dashboard). Деплой **нативно** (macOS / Linux / Windows), **Docker / Colima** или **Kubernetes** (`deploy/k8s`). Автоматизация браузера — через **расширение MV3** в вашем профиле Chrome, **без** Chrome DevTools MCP и без облачного реле.

## Кому подходит / MCP-клиенты

Архивация и автоматизация **веб**-чатов в вашей сессии Chrome. MCP-клиент подключаете вы — рантайм агентов в продукт не входит:

| Клиент | Роль |
|--------|------|
| **Cursor** | Агент в IDE + MCP (расширение Chrome + MCP; листинг в маркетплейсе на согласовании) |
| **Claude Desktop** | MCP-клиент Anthropic (подача расширения в процессе) |
| **LangChain** | Локальная OpenAI-совместимая модель, вызывающая инструменты Chat Export |
| **Другие** | Любой Streamable HTTP MCP на `http://127.0.0.1:8765/mcp` |

## Сценарии использования

Практические паттерны для расширения и локального MCP-моста — второй мозг в Obsidian, bake-off моделей, исследовательские агенты, датасеты, эксперименты с сессиями и «контент-ферма» (с предупреждениями про ToS): **[Сценарии использования](Use-Cases-RU)** · [EN](Use-Cases). Опциональный гайд: [локальная LLM через LangChain](Local-LLM-Bonsai-27B-Guide-RU) (Bonsai-27B — лишь пример стека).

См. оглавление на [Home](Home) (EN/RU ссылки):

- [Архитектура](Architecture-RU) ([EN](Architecture))
- [Форматы экспорта (семантика текста)](Export-Formats-RU) ([EN](Export-Formats))
- [Сценарии использования](Use-Cases-RU) ([EN](Use-Cases))
- [Установка и быстрый старт](Installation-and-Quickstart-RU) ([EN](Installation-and-Quickstart))
- [Нативный деплой, Docker и Kubernetes](Native-and-Kubernetes-Deployment-RU) ([EN](Native-and-Kubernetes-Deployment))
- [Локальная LLM через LangChain (гайд)](Local-LLM-Bonsai-27B-Guide-RU) ([EN](Local-LLM-Bonsai-27B-Guide))
- [MCP: инструменты и профили](MCP-Tools-and-Profiles-RU) ([EN](MCP-Tools-and-Profiles))
- [Поддерживаемые платформы](Supported-Platforms-RU) ([EN](Supported-Platforms))
- [Сохранение и Shift (v2.0.6)](Saving-and-Shift-Modes-RU) ([EN](Saving-and-Shift-Modes))
- [Дашборд и безопасность](Dashboard-and-Security-RU) ([EN](Dashboard-and-Security))
- [FAQ и решение проблем](FAQ-and-Troubleshooting-RU) ([EN](FAQ-and-Troubleshooting))
- [Участие в разработке](Contributing-RU) ([EN](Contributing))

**Репозитории:** [extension](https://github.com/svergio/chat-export-extension) · [server](https://github.com/svergio/chat-export-server) · [dashboard](https://github.com/svergio/chat-export-dashboard)

**Каталоги MCP:** [![MCP Servers](https://img.shields.io/badge/MCP_Servers-listed-2563eb)](https://mcpservers.org/ru/) · [![Glama MCP score](https://glama.ai/mcp/servers/svergio/chat-export-server/badges/score.svg)](https://glama.ai/mcp/servers/svergio/chat-export-server)

**Правовая информация и двухступенчатое соглашение (ToS):** использование стека регулируется двухуровневым соглашением (`LEGAL.md` в репозиториях):
1. **Базовое соглашение (General Legal / Account Ban Risk ToS)** — ручной экспорт и локальное хранение; пользователь самостоятельно отвечает за соблюдение правил платформ и риски блокировки аккаунта.
2. **Расширенный режим MCP (Advanced MCP Mode ToS)** — требует отдельного подтверждения перед включением моста и автоматизации (`chat_ask`, `chats_create`, `chats_send`, `chats_delete`), так как автоматические действия несут повышенный риск лимитов и ограничений со стороны провайдеров.

**Поддержка:** [DonationAlerts](https://www.donationalerts.com/r/svwergio_mel)
