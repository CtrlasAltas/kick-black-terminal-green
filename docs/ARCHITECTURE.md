# Architecture and quick feature map

Canonical installable source: `kick-black-terminal-green.user.css` on `main`. The basic Stylus-paste edition `kick-black-terminal-green-stylus-paste.css` must match the scoped CSS body (ignoring indentation/blank lines); it has no UserCSS metadata or domain wrapper. `firefox-pip-usercontent-optional.css` is separate and experimental, not required for normal styling.

| Numbered section in canonical CSS | Responsibility |
| --- | --- |
| 01 | Shared four-color BTG palette and derived states |
| 02 | Native Kick and Edge semantic theme tokens |
| 03–04 | Canvas, navigation, component controls, forms and focus |
| 05 | Live/offline channel chat |
| 06 | Player chrome, not video imagery |
| 07 | Focused hard-coded light UI corrections (search, rewards, popup timers, channel points) |
| 08 | Username brightness; preserve original hue |
| 09–10 | Dashboard scope, session status, stream preview, switches, sidebar icons |
| 11–14 | Live duration fallback, creator toolbar, header trophy reward and Kick's PiP control |

## Guardrails

- URL prefixes: https://kick.com/, https://www.kick.com/, https://dashboard.kick.com/.
- Preserve the original four BTG colors; the native status and identity palettes are intentional.
- Change the canonical CSS first, then sync the plain-paste edition. Do not blanket recolor imagery, badges, emotes, status colors or SVG geometry. Maintain semantic focus and control states.
- The player overlay is different from Firefox's browser-managed PiP toggle. Treat the optional Firefox profile snippet as independent.
- Maintain authentic privacy-redacted screenshots and inspect both viewing and dashboard pages for any new site changes.

See [README](../README.md), [testing](TESTING.md) and [changelog](../CHANGELOG.md).
