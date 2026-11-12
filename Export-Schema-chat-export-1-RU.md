# Схема экспорта: chat-export — 1

**Id:** `chat-export/1` (дефолт везде).

Канонический layout Chat Export: MD-фенсы (`sys` / `user:` / `assistant:` / `sources`) и JSON с `"schema": "chat-export/1"` плюс `messages[{ role, role_tag, text, … }]`. YAML/HTML/PDF — тот же поток сообщений.

## Когда выбирать

- Архив и vault
- Свой сплиттер по `` ```md ``
- Дефолт MCP `chats_export`, если `schema` не передан

Примеры: хаб [Форматы экспорта](Export-Formats-RU).

## В UI

Попап расширения → Расширенные → **Схемы экспорта** → дефолт `chat-export — 1`. Оверрайды по формату наследуют дефолт при «Как дефолт». Панель на странице по-прежнему только форматы MD/YAML/JSON/HTML/PDF.
