# Installation and Quickstart

## 1. Extension (Chrome)

1. Clone [chat-export-extension](https://github.com/svergio/chat-export-extension) and run `npm run build`.
2. Chrome → `chrome://extensions` → **Developer mode** → **Load unpacked** → select the repo folder.
3. Open a supported site and **reload the tab** after each extension update.

## 2. Server (Node 22.13+)

```sh
git clone https://github.com/svergio/chat-export-server.git
cd chat-export-server
npm install && npm run build
chat-export-server key new    # print once; hash stored in ~/.chat-export
chat-export-server start      # http://127.0.0.1:8765
```

Data directory: `~/.chat-export` (override with `CHAT_EXPORT_HOME`).

## 3. Link extension to server

1. Extension popup → Advanced: host `127.0.0.1`, port `8765`.
2. Enroll with a **browser gateway token** (`ceb_…`) from the server or dashboard.
3. Enable platforms you use; turn on automation gates (`allowCreate`, etc.) only if you need MCP create/delete.

## 4. Cursor MCP (HTTP)

```json
{
  "mcpServers": {
    "chat-export": {
      "url": "http://127.0.0.1:8765/mcp",
      "headers": { "Authorization": "Bearer cem_YOUR_KEY" }
    }
  }
}
```

Create `cem_` keys with `chat-export-server key new`. Never commit real tokens.

## 5. Dashboard (optional)

Build [chat-export-dashboard](https://github.com/svergio/chat-export-dashboard) (`npm run build`) and copy `public/` into `chat-export-server/dashboard/public/`, or use the server submodule. Open `http://127.0.0.1:8765/dashboard/` and sign in with the admin session configured on the server.
