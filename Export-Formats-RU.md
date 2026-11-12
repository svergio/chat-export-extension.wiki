# Форматы экспорта — как выглядит текст

Chat Export пишет **текущий** чат (не полный дамп аккаунта). Форматы: **Markdown**, **YAML**, **JSON**, **HTML**, **PDF**. Несколько форматов сразу — в **папку** или **zip**. Имена файлов: `{platform}-{title}-{date}.{ext}`.

Здесь **семантика вывода** — роли, метаданные, источники и тело сообщений — чтобы парсить или кормить vault / distill.

## Общая модель сообщения

| Поле | Смысл |
|------|--------|
| `role` | Логическая роль: `user`, `assistant` или slug провайдера |
| `role_tag` / маркер роли | Тег в MD-фенсах и в JSON — `user`, `assistant`, `chatgpt`, `grok`, `claude`, … |
| `text` | Тело (DOM → `htmlToMarkdown`) |
| `links` | Опционально `[{ text, href }]` |
| `sources` | Опционально цитаты `[{ title, url }]` |

**Мета** (если есть): `platform`, `url`, `title`, `exported` / `exported_at`, `chat_id`, `model`, `user_name`, `user_handle`, `user_email`.

---

## Markdown (`.md`) — фенсы под парсинг

1. **Один system-фенс** — info `md`, первая строка `sys`, дальше `ключ: значение`.
2. **Каждое сообщение** — пустой фенс с меткой роли и двоеточием (`user:`, `assistant:`, …), пустая строка, затем тело.
3. **Опционально sources** — метка `sources`, нумерованные Markdown-ссылки.

Пример:

````markdown
```md
sys
platform: chatgpt
url: https://chatgpt.com/c/…
title: Bake-off notes
exported: 2026-11-12T05:00:00.000Z
chat_id: …
model: gpt-5
```

```md
user:
```

What is the capital of France?

```md
assistant:
```

Paris.

```md
sources
1. [Wikipedia](https://en.wikipedia.org/wiki/Paris)
```
````

**Как парсить MD:** блоки с info `md` → первая строка = метка → остальное payload; текст между маркером роли и следующим фенсом = тело. Код внутри ответа — обычные `` ```lang ``.

---

## JSON (`.json`) — `schema: chat-export/1`

```json
{
  "schema": "chat-export/1",
  "platform": "chatgpt",
  "url": "https://chatgpt.com/c/…",
  "title": "Bake-off notes",
  "exported_at": "2026-11-12T05:00:00.000Z",
  "chat_id": "…",
  "model": "gpt-5",
  "messages": [
    {
      "role": "user",
      "role_tag": "user",
      "text": "What is the capital of France?"
    },
    {
      "role": "assistant",
      "role_tag": "assistant",
      "text": "Paris.",
      "sources": [
        { "title": "Wikipedia", "url": "https://en.wikipedia.org/wiki/Paris" }
      ]
    }
  ]
}
```

Сначала проверяйте `schema === "chat-export/1"`. Для UI — `role_tag`, для фильтра — `role`. Пустые опциональные поля не пишутся.

---

## YAML / HTML / PDF

- **YAML** — те же мета-ключи + `messages:` с `text: |` и опциональными `links` / `sources`.
- **HTML** — `<article>`, мета в `<dl>`, сообщения в `<section data-role="…">`.
- **PDF** — выделяемый текст (в т.ч. кириллица), не скриншот; для автопарсинга хуже JSON/MD.

## Это не

- Не bulk-ZIP OpenAI Conversations.json.
- Не ShareGPT / Alpaca JSONL по умолчанию (конвертеры — по запросу в issues).
- Не гарантия заполнения всех мета-полей на каждом провайдере.

## Фидбек

Нужен другой канон — [issues](https://github.com/svergio/chat-export-extension/issues). Текущие MD/JSON остаются дефолтом, пока не появится явно лучший формат.
