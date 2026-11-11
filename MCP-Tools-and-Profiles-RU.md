# MCP: инструменты и профили

Эндпоинт: `http://127.0.0.1:8765/mcp`. Заголовок: `Authorization: Bearer cem_…`.

## Инструменты

**Браузеры:** `browsers_list`, `browsers_bind`, `browsers_status`

**Платформы:** `platforms_list`, `platforms_capabilities`

**Чаты:** `chats_list`, `chats_get`, `chats_export`, `chats_create`, `chats_send`, `chats_delete` (удаление — `confirm: true` и флаги безопасности)

**Очереди:** `jobs_enqueue`, `jobs_status`, `jobs_list`, `jobs_cancel` — длинные ask/export/delete.

**Ask:** `chat_ask`

**Кеш:** `chat_cache_sync`, `chat_cache_read`, `chat_cache_append`, `chat_cache_update_block`, `chat_cache_delete`

**Проекты** (где поддерживается): список/создание/перенос — нужен `allowProjects`.

## Профили `full` и `small`

| Профиль | Назначение |
|---------|------------|
| **full** | Агенты: чаты, jobs, кеш, проекты |
| **small** | В основном чтение: list/get/export |

Актуальный список — в README сервера и `platforms_capabilities`.

## Cursor и mcpo

**Cursor:** HTTP MCP в `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "chat-export": {
      "url": "http://127.0.0.1:8765/mcp",
      "headers": { "Authorization": "Bearer cem_ВАШ_КЛЮЧ" }
    }
  }
}
```

Ключи: `chat-export-server key new` (`cek_` / `cem_`); в `~/.chat-export/keys.json` только хеши.

**mcpo (Open WebUI):** проксируйте тот же URL `http://127.0.0.1:8765/mcp` с заголовком `Authorization`. Cursor может ходить напрямую, без mcpo.

Порядок: сервер → MCP-ключ → мост расширения с `ceb_` → вкладка провайдера → `browsers_bind`.

## `chat_ask` и `request_id`

- Короткий вопрос — `chat_ask`.
- Долгие операции — `jobs_enqueue` + `jobs_status`.
- **`request_id`** связывает ответ с логом и audit.

## Кеш

1. `chat_cache_sync` — синхронизация с вкладкой.
2. `chat_cache_read` — чтение.
3. `chat_cache_append` / `update_block` — правки локально; отправка в провайдер через `chats_send`.

Данные только на вашем диске.
