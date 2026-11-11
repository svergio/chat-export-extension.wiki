# FAQ and troubleshooting

## Extension bar missing

Reload the **page tab** after loading or updating the unpacked extension. Check host is in the platform list and enabled in the popup.

## MCP `NOT_BOUND`

Call `browsers_list`, then `browsers_bind` with an online `browserId`. Ensure the extension shows connected to `127.0.0.1:8765`.

## `UNAUTHORIZED`

Wrong or expired `cem_` / `ceb_` token. Regenerate with `chat-export-server key new` or re-enroll the browser from the dashboard.

## `CREATE_DISABLED` / `DESTRUCTIVE_DISABLED`

Toggle **allowCreate** / **allowDestructive** in extension advanced settings and matching server gates.

## Jobs stuck in `waiting_host`

Browser offline or tab closed. Reconnect extension; job lanes resume on reconnect.

## Grok-X: `Grok X submit failed`

Often after aggressive cache wipe or stale conversation URL. Open a fresh `/i/grok` thread, retry `chat_ask` or UI create; see open issue on grok-x submit.

## Export empty or partial

Wait for the assistant message to finish rendering. For long threads use `chat_cache_sync` then `chats_export`.

## Dashboard blank after update

Rebuild dashboard, rsync `public/` into `chat-export-server/dashboard/public/`, restart server (`ensure-daemon.mjs --force-restart` in dev setups).

## Legal

Export **your** data for portability. You are responsible for each provider's Terms of Service. Not legal advice.
