# Поддерживаемые платформы

| Платформа | Хосты | Экспорт | MCP | Заметки |
|-----------|-------|---------|-----|---------|
| **ChatGPT** | `chatgpt.com` | MD/YAML/JSON/HTML/PDF | Полный цикл ops | Проекты — где есть в UI |
| **Grok** | `grok.com` | то же | то же | Не путать с X Grok |
| **X Grok** | `x.com/i/grok` | то же | Частично UI-first | Drawer на постах |
| **GitHub Copilot** | `github.com/copilot*` | то же | то же | Только веб-чат Copilot |
| **Claude** | `claude.ai` | то же | то же | Свой DOM проектов |

Остальные площадки из roadmap (Gemini, DeepSeek, …) — вне текущего релиза.

## Два браузера

Два профиля Chrome → два WebSocket, отдельные очереди. Второй токен `ceb_` в дашборде **Браузеры**.

## Нестабильные сценарии

См. [FAQ-and-Troubleshooting-RU](FAQ-and-Troubleshooting-RU): Grok/X chatId, submit на grok-x, Copilot model picker, ChatGPT send во время стрима.
