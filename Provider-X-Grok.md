# X Grok (`grok-x`)

Hosts: `x.com/i/grok`, `twitter.com/i/grok`.

Bar sits in the X Grok composer row (React Native Web layout). Styling uses `[data-chat-export-bar="grok-x"]` — not volatile `css-*` hashes.

## Gallery

| Dark | Light |
|------|-------|
| ![Bar dark](providers/grok-x/bar-dark.png) | ![Bar light](providers/grok-x/bar-light.png) |

![Menu](providers/grok-x/menu.png)

![Demo](providers/grok-x/demo.gif)

## Notes

- **v2.0.6** exports the **conversation thread via API**, not the X sidebar chrome.
- Flex row height should match native composer (check `parent` probe in QA matrix).
