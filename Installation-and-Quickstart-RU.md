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
