# Схема экспорта: sharegpt — 1

**Id:** `sharegpt/1`

ShareGPT-стиль для distill / fine-tune. JSON/YAML: `conversations: [{ from, value }]` (`human` / `gpt`). Markdown — заголовки `### human` / `### gpt` и маркер `<!-- schema: sharegpt/1 -->`. HTML/PDF — тот же список сообщений с id схемы в шапке.

## Пример (JSON)

```json
{
  "schema": "sharegpt/1",
  "platform": "chatgpt",
  "title": "Bake-off notes",
  "conversations": [
    { "from": "human", "value": "What is the capital of France?" },
    { "from": "gpt", "value": "Paris." }
  ]
}
```

## Когда выбирать

- Тулзы fine-tune / ShareGPT с `from`/`value`
- Для архива с фенсами — `chat-export/1`

## В UI

Попап → Расширенные → **Схемы экспорта**: дефолт `sharegpt — 1` или оверрайд только JSON. Панель на странице не меняется.

MCP: `chats_export(..., schema: "sharegpt/1")`. На сервере: `settings.exportSchema` в `config.json`.
