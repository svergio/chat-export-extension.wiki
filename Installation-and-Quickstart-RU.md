# Установка и быстрый старт

## 1. Расширение (Chrome)

1. Клонируйте [chat-export-extension](https://github.com/svergio/chat-export-extension), выполните `npm run build`.
2. Chrome → `chrome://extensions` → **Режим разработчика** → **Загрузить распакованное** → папка репозитория.
3. Откройте поддерживаемый сайт и **перезагрузите вкладку** после обновления расширения.

## 2. Сервер (Node 22.13+)

```sh
git clone https://github.com/svergio/chat-export-server.git
cd chat-export-server
npm install && npm run build
chat-export-server key new
chat-export-server start
```

Каталог данных: `~/.chat-export` (`CHAT_EXPORT_HOME` для переопределения).

## 3. Связка с расширением

1. Попап → Дополнительно: хост `127.0.0.1`, порт `8765`.
2. Подключите **токен браузера** (`ceb_…`) с сервера или дашборда.
3. Включите нужные платформы; `allowCreate` / `allowDestructive` — только если нужны операции MCP.

## 4. Cursor MCP (HTTP)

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

Ключи `cem_`: `chat-export-server key new`. Не публикуйте токены в git.

## 5. Дашборд (опционально)

Соберите [chat-export-dashboard](https://github.com/svergio/chat-export-dashboard), скопируйте `public/` в `chat-export-server/dashboard/public/`. Откройте `http://127.0.0.1:8765/dashboard/`.

## Справка по настройке

### Расширение (`ce.settings`)

| Поле | По умолчанию | Заметки |
|------|--------------|---------|
| `serverOn` | `false` | Мост WebSocket |
| `host` / `port` | `127.0.0.1` / `8765` | Как у сервера |
| `apiKey` | пусто | `ceb_…` с сервера или **Браузеры** в дашборде |
| `allowDestructive` | `false` | Удаление через MCP |
| `rpcTimeoutS` | `60` | Таймаут RPC |

Подробнее: [README extension — Configuration](https://github.com/svergio/chat-export-extension#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0).

### Каталог сервера (`CHAT_EXPORT_HOME`, по умолчанию `~/.chat-export`)

```text
config.json   # порт, пароль дашборда, платформы
keys.json     # только хеши MCP-ключей
audit.log
exports/
server.log
```

Смените `dashboard.password` до общего доступа к ПК. Удобнее **`.env`** (копия [`.env.example` сервера](https://github.com/svergio/chat-export-server/blob/main/.env.example)): `CHAT_EXPORT_ADMIN_PASS`, `CHAT_EXPORT_MCP_TOKEN`, `CHAT_EXPORT_BROWSER_TOKENS`, `CHAT_EXPORT_HOME`, `CHAT_EXPORT_PORT` и др. перекрывают `config.json` при старте.

### Docker + Colima (опционально)

**Docker Desktop не нужен.** На macOS — [Colima](https://github.com/abiosoft/colima):

```sh
colima start
docker context use colima
cp .env.example .env    # минимум CHAT_EXPORT_ADMIN_PASS
docker --context colima compose build
docker --context colima compose up -d
curl -sS http://127.0.0.1:8765/health
```

Данные — том Compose → `/data` в контейнере. Остановите контейнеры, если порт `8765` нужен локальному демону. Отдельный nginx-фронт: README сервера и [дашборда](https://github.com/svergio/chat-export-dashboard) + `docker-compose.yml`.

Демон сопровождения: `tmp-scripts/ensure-daemon.mjs` — порт `8765`, опция `--sync-mcp-json` для `.cursor/mcp.json`.

### Cursor MCP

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

Цепочка: `key new` → MCP config → `browsers_bind` → `chats_list` / `chat_ask`.

### Вход в дашборд

URL: `http://127.0.0.1:8765/dashboard/`. Логин/пароль из `config.json` (`admin` / `changeme` по умолчанию). Bearer `cem_` сюда не подставляется — отдельный секрет для MCP.
