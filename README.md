# Time Blocks

English | [简体中文](README.zh-CN.md)

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)

Turn time into blocks: 144 blocks a day, 168 blocks a week, one block a day for a month or a year.

A local-first, zero-dependency visual time tool. All interface and logic live in a single `index.html`; there is no build step, backend, analytics script, or external resource request.

- Use it online: <https://sakishum.com/tools/time-blocks/>
- About: <https://sakishum.com/tools/time-blocks/about/>
- Terms of use: <https://sakishum.com/tools/time-blocks/terms.html>
- GitHub: <https://github.com/sakishum/time-blocks>

![Time Blocks interface in English](https://sakishum.com/images/time-blocks/time-blocks-og-en.webp)

## Features

- **Day view**: a 12×12 grid, 144 blocks, 10 minutes each
- **Week view**: 7 days × 24 hours, 168 blocks
- **Month / Year views**: one block per day
- Click a block, or select it by keyboard and press `Enter` / Space to mark it
- Use the arrow keys or `Home` / `End` to move between blocks
- Press `1`–`4` to switch between Day / Week / Month / Year
- The Day view starts in one-screen mode on first visit; if you turn it off manually, that choice is remembered
- Week / Month / Year keep the regular scrolling layout by default
- `Cmd/Ctrl + E` toggles focus mode:
  - The Day view becomes a 16×9 one-screen layout that scales with the viewport height and shows all 144 blocks
  - Week / Month / Year keep their existing focus layout
  - Exiting returns to the original 12×12 readable layout
- Two color themes, Mint and Peach, with light and dark modes
- The top-right toolbar offers one-screen mode, browser Full screen, and the 12-language About page
- The header links to the blog (sakishum.com) and the apps site (app.sakishum.com)
- Clean paths for language, one-screen, and About: `/tools/time-blocks/ja/`, `/ja/focus/`, `/ja/about/`
- Time replay, doodles, and share links
- 12 interface languages
- `localStorage` stores marks, doodles, view, language, theme, light/dark mode, and one-screen preferences
- No backend, cookies, analytics, or external font / script / image requests

## Run locally

No dependencies or build step are required:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

You can also double-click `index.html` directly. A local HTTP server is recommended if you want to test share links.

## Files

| File | Description |
| --- | --- |
| `index.html` | The whole app: HTML / CSS / JS are inline |
| `terms.html` | Terms of use in Chinese and English; footer matches the homepage |
| `about.html` | Help in 12 languages; footer matches the homepage |
| `images/time-blocks/time-blocks-og-en.webp` | 1200×630 English README preview (WebP) |
| `images/time-blocks/time-blocks-og-zh.webp` | 1200×630 Chinese README preview (WebP) |
| `images/time-blocks/time-blocks-og.png` | 1200×630 PNG for the site og:image |
| `favicon.ico`, `favicon.svg`, `apple-touch-icon.png` | Block-clock favicons (16 / 32 / 48 / 180 px) |
| `README.md` / `README.zh-CN.md` | English and Chinese READMEs |
| `LICENSE.md` | Full MITNC-1.0 license text |

## Data and privacy

Marks, doodles, view, language, theme, light/dark mode, and one-screen preferences are stored only in the current browser's `localStorage`. The page does not upload this data and has no backend. Time calculations follow the current device and browser time zone.

## License

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE.md) · SPDX: `LicenseRef-MITNC-1.0`

MITNC is a modified MIT license that excludes Anthropic and its affiliates. See [LICENSE.md](LICENSE.md) for the full terms. It is not an OSI-approved open-source license.
