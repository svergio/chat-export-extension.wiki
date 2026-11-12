# Export schema: chat-export — 1

**Id:** `chat-export/1` (default everywhere).

Canonical Chat Export layout: parse-friendly Markdown fences (`sys` / `user:` / `assistant:` / `sources`) and JSON with `"schema": "chat-export/1"` plus `messages[{ role, role_tag, text, … }]`. YAML/HTML/PDF use the same message stream.

## When to pick

- Archiving and vaults
- Writing your own splitter on `` ```md `` fences
- Default for MCP `chats_export` when no `schema` is passed

Full fence/JSON examples: [Export formats](Export-Formats) hub.

## Choose in the UI

Extension popup → Advanced → **Export schemas** → Default schema = `chat-export — 1`. Per-format overrides inherit this when set to “Use default”. The on-page export bar still only toggles MD/YAML/JSON/HTML/PDF.
