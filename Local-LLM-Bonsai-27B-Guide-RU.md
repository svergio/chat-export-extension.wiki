# Опциональный сценарий: локальная LLM + Bonsai-27B

> **Границы продукта:** Chat Export — **автономный** стек: расширение Chrome MV3 + `chat-export-server` (+ опциональный дашборд). Автоматизация идёт через мост расширения в **ваших** залогиненных вкладках. **Не нужны** Chrome DevTools MCP (CDT), **не поставляется** код агентов и **нет** зависимости от BibLLMsteak, NodeRed или Open WebUI. Ниже — **пример** подключения **внешнего** MCP-клиента (Cursor, Claude Desktop, Open WebUI или локальный OpenAI-совместимый сервер) к `http://127.0.0.1:8765/mcp`.

---

## Пример: «локальный мозг + веб-консилиум»

Быстрая приватная модель вроде **Bonsai-27B** (oMLX на Apple Silicon или любой локальный `/v1`) может быть оркестратором, а **Chat Export** — list/export/ask в восьми веб-интерфейсах. Среду агента вы поднимаете сами; в репозиториях Chat Export её нет.

Типичные плюсы схемы:

1. **Без API за токен** у вендоров — запросы идут через уже открытые сессии Chrome.
2. **Локальный синтез** — сырой контекст остаётся у локальной модели; наружу — сжатые подвопросы; экспорты в `~/.chat-export/exports/`.
3. **Несколько провайдеров** — `chat_ask`, `jobs_enqueue`, `jobs_status` вместо ручного переключения вкладок.

---

## Архитектура (пример)

```mermaid
flowchart LR
  subgraph Local["Ваша машина"]
    LLM["Локальная LLM\n(напр. Bonsai-27B :8000/v1)"]
    Client["Любой MCP-клиент\n(Cursor, Open WebUI, свой агент)"]
    Server["chat-export-server\n127.0.0.1:8765/mcp"]
  end

  subgraph Browser["Chrome (ваша сессия)"]
    Ext["Расширение Chat Export\nWebSocket ceb_"]
    Web["8 веб-интерфейсов провайдеров"]
  end

  LLM <-->|"Ваш рантайм агента"| Client
  Client <-->|"Streamable HTTP MCP\nBearer cem_..."| Server
  Server <-->|"WebSocket RPC"| Ext
  Ext <-->|"Автоматизация на странице"| Web
```

---

## Подключение любого MCP-клиента

### Cursor (пример)

```json
{
  "mcpServers": {
    "chat-export": {
      "url": "http://127.0.0.1:8765/mcp",
      "headers": {
        "Authorization": "Bearer cem_ВАШ_КЛЮЧ"
      }
    }
  }
}
```

### Streamable HTTP MCP (общий случай)

Тот же URL. Пример переменных для **собственного** агента:

```bash
export CHAT_EXPORT_MCP_URL="http://127.0.0.1:8765/mcp"
export CHAT_EXPORT_MCP_TOKEN="cem_ВАШ_КЛЮЧ"
```

```json
{
  "chat-export": {
    "transport": "streamable_http",
    "url": "http://127.0.0.1:8765/mcp",
    "headers": {
      "Authorization": "Bearer ${CHAT_EXPORT_MCP_TOKEN}"
    },
    "timeout_s": 180
  }
}
```

Base URL и id модели для локальной LLM настраиваются **в вашем** агенте, не в репозиториях Chat Export.

---

## Рекомендуемый набор инструментов MCP

- `browsers_status` — проверка моста Chrome.
- `chats_list`, `chat_read` / `chats_get`, `chats_export`
- `chat_ask`
- `jobs_enqueue`, `jobs_status`, `jobs_list`, `jobs_cancel`

Для долгих ответов: `timeout_s=180`, `rpcTimeoutS=180` в расширении или `wait: false` + опрос jobs.

---

## Пример цикла «консилиум»

1. `browsers_status`.
2. `chat_ask` или `jobs_enqueue` на 2–3 провайдерах.
3. Опрос `jobs_status`, `chats_export` в Markdown.
4. Итоговую заметку пишет **ваша** локальная модель из файлов на диске (Obsidian и пр. — **ваши** инструменты).

---

## См. также

- [Установка и быстрый старт](Installation-and-Quickstart-RU)
- [Нативный деплой, Docker и Kubernetes](Native-and-Kubernetes-Deployment-RU)
- [MCP: инструменты и профили](MCP-Tools-and-Profiles-RU)
- [Дашборд и безопасность](Dashboard-and-Security-RU)
