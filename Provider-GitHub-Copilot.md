# GitHub Copilot (`copilot`)

Hosts: `github.com/copilot*`.

Bar mounts in the **extra tools** row (`display: contents` host). Format chip follows **attach** icon chips; download stays a 32px icon control.

## Gallery

| Dark | Light |
|------|-------|
| ![Bar dark](providers/copilot/bar-dark.png) | ![Bar light](providers/copilot/bar-light.png) (GitHub theme toggle may be required for true light chrome) |

![Menu](providers/copilot/menu.png)

![Demo](providers/copilot/demo.gif)

## Notes

- **v2.0.6** fixes remount loops that closed the menu immediately (`isRendered` guard).
- Menus use Copilot-themed CSS variables for popovers.
