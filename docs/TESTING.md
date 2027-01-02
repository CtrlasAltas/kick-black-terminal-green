# Testing and regression checklist

## Automated

Shared Actions validation checks UserCSS metadata, version policy, exact update URL, exact approved prefixes, delimiter balance and canonical/plain-paste CSS parity. It does not replace visual testing.

## Firefox + Stylus review

- Install candidate separately; keep one Kick style enabled.
- Home, sidebar, categories, channel, video/replay hover preview, search.
- Live/offline chat, editor, emote picker, channel points, username original-hue brightness.
- Weekly reward/trophy menu, locked reward timer, sidebar hover-card time, replay lock/time and input borders.
- Player controls, seek/volume, Kick PiP button; do not filter stream imagery.
- Creator and moderator dashboards: stream preview/offline marker, session status, toolbar, switches (both states), search and right-hand help/info icons.
- Dialogs, tooltips, controls, focus, hover, active, selected and disabled states; narrow width.
- Optional browser-managed Firefox PiP snippet tested only if relevant, separately from UserCSS.

## Release gate

Check stable update URL/namespace, plain-paste parity, preservation of identity/status colors and user assets, accurate README/changelog, privacy-redacted screenshots, Firefox/Stylus confirmation and maintainer approval. Any Chromium-only or rare states remain unverified unless personally tested.

## Stable release verification

The first stable release is promoted from Alpha 4 after hands-on testing on Firefox with Stylus. KICK may update its website, add features, or change component styles; bugs, unthemed elements and new interface changes will be investigated and addressed in future updates when discovered or reported. Other browsers have not been comprehensively tested.
