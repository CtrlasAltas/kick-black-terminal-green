# KICK — Black Terminal Green

A pure-black, muted terminal-green **KICK userstyle** for the **Stylus** browser extension. Designed for comfortable low-light viewing, with subdued text, borders, hover states and controls.

**Current version:** 1.0.0 · **License:** GPL-3.0-only · **Tested:** Firefox with Stylus

![KICK Black Terminal Green theme running in Firefox](assets/kick-black-terminal-green-preview.webp)

*Actual screenshot of the tested theme, with usernames, avatars, chat content, identifying title text and thumbnail overlays obscured for privacy.*

## Install with Stylus

[**Install Black Terminal Green from GitHub**](https://raw.githubusercontent.com/CtrlasAltas/kick-black-terminal-green/main/kick-black-terminal-green.user.css) · [**View on UserStyles.world**](https://userstyles.world/style/32334/kick-black-terminal-green) · [**Release downloads**](https://github.com/CtrlasAltas/kick-black-terminal-green/releases/latest)

The [UserStyles.world installation](https://userstyles.world/api/style/32334.user.css) automatically mirrors source updates from this repository. Install from either source, not both.

1. Install [Stylus for Firefox](https://addons.mozilla.org/firefox/addon/styl-us/).
2. Open the UserCSS installation link and confirm installation in Stylus.
3. Disable any other KICK userstyles or recoloring extensions for KICK to avoid conflicts.
4. Refresh KICK.

The complete UserCSS is scoped to `kick.com`, `www.kick.com` and `dashboard.kick.com`. It includes an update URL pointing to the GitHub main branch. Install only one copy of this style at a time. If you previously tested an alpha, disable it before installing the release.

For an existing regular (non-UserCSS) Stylus style, use [the plain CSS edition](kick-black-terminal-green-stylus-paste.css) and set these URL prefixes manually: `https://kick.com/`, `https://www.kick.com/`, `https://dashboard.kick.com/`.

## Palette

| Role | Color |
| --- | --- |
| Background | `#000000` |
| Surfaces | `#000F00` |
| Borders and interaction | `#25452C` |
| Base text | `#456F4D` |

Derived muted greens distinguish text, controls, hover, focus and selected states.

## Coverage

- Homepage, navigation, sidebars, channel pages, videos, categories and discovery.
- Live chat, editor, emote picker, channel points and username hue-preserving brightness reduction.
- Player controls, pop-out button from KICK's control bar and preview hover cards.
- Search, rewards, dialogs, tooltips and focus outlines.
- Creator and moderator dashboards, including session status, stream preview, widget toolbar and switch controls.
- Native stream artwork, emotes, badges, branding and layout are preserved where possible.
- CSS-only. No scripts, analytics, remote images or data collection in the stylesheet.

## Compatibility and support

The first stable release is promoted from Alpha 4 after hands-on testing on Firefox with Stylus. KICK may update its website, add features, or change component styles; bugs, unthemed elements and new interface changes will be investigated and addressed in future updates when discovered or reported. Other browsers have not been comprehensively tested.

The subdued color palette is intentional and may not meet the usual 4.5:1 contrast recommendation for normal text. Adjust the palette variables or disable the style if greater readability is needed.

KICK's own picture-in-picture control is themed. Firefox's floating native Picture-in-Picture toggle is browser-managed and not accessible to ordinary website CSS. The [optional Firefox userContent.css snippet](firefox-pip-usercontent-optional.css) is experimental and separate from the Stylus style; append it to your existing Firefox profile `chrome/userContent.css` only if desired. It is not required for the theme.

## Report bugs or request improvements

[Open an issue](https://github.com/CtrlasAltas/kick-black-terminal-green/issues/new) with your browser and Stylus versions, theme version, page/feature affected, and a screenshot with all personal information obscured. Never include sign-in information, cookies, stream keys, or private chat details.

[Changelog](CHANGELOG.md) · [Release history](https://github.com/CtrlasAltas/kick-black-terminal-green/releases)

## Maintenance and collection

[Browse all CtrlasAltas Stylus themes](https://github.com/CtrlasAltas/stylus-themes) · [Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md)

## License

Copyright © 2026 CtrlasAltas. Released under the [GNU General Public License v3.0](LICENSE), GPL-3.0-only.

Independent community-made userstyle; not affiliated with or endorsed by KICK.
