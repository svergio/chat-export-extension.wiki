# Поддерживаемые платформы

Закрыто и выпущено в релизе расширения **v2.0.3+** — **восемь** веб-провайдеров (`chatgpt`, `grok`, `grok-x`, `copilot`, `claude`, `qwen`, `deepseek`, `perplexity`; панель экспорта + полный цикл MCP при подключённом сервере). **Gemini в стек не входит.**

| Платформа (`id`) | Статус | Хосты | Экспорт | MCP | Заметки |
|------------------|--------|-------|---------|-----|---------|
| **ChatGPT** (`chatgpt`) | Shipped (v2.0.3+) | `chatgpt.com`, `chat.openai.com` | MD/YAML/JSON/HTML/PDF | Полный цикл ops | Проекты — где есть в UI |
| **Grok** (`grok`) | Shipped (v2.0.3+) | `grok.com` | то же | то же | Не путать с X Grok |
| **X Grok** (`grok-x`) | Shipped (v2.0.3+) | `x.com/i/grok`, `twitter.com/i/grok` | то же | Частично UI-first | Drawer на постах |
| **GitHub Copilot** (`copilot`) | Shipped (v2.0.3+) | `github.com/copilot*` | то же | то же | Только веб-чат Copilot |
| **Claude** (`claude`) | Shipped (v2.0.3+) | `claude.ai` | то же | то же | Свой DOM проектов |
| **Qwen** (`qwen`) | Shipped (v2.0.3+) | `chat.qwen.ai` | то же | то же | Блоки reasoning в экспорте |
| **DeepSeek** (`deepseek`) | Shipped (v2.0.3+) | `chat.deepseek.com` | то же | то же | DeepThink / Search в композере |
| **Perplexity** (`perplexity`) | Shipped (v2.0.3+) | `perplexity.ai`, `www.perplexity.ai` | то же | то же | Источники в экспорте |

## Roadmap (не в релизе)

**Gemini** и прочие хосты из внутреннего `docs/platforms.md` — вне v2; в сборке не обещаем, пока нет `content/<id>.js`.

## Два браузера

Два профиля Chrome → два WebSocket, отдельные очереди. Второй токен `ceb_` в дашборде **Браузеры**.

## Нестабильные сценарии

См. [FAQ-and-Troubleshooting-RU](FAQ-and-Troubleshooting-RU): Grok/X chatId, submit на grok-x, Copilot model picker, ChatGPT send во время стрима.
