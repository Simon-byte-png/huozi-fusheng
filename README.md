English | [简体中文](./README_CN.md)

# Huozi Fusheng (活字·复生)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Python](https://img.shields.io/badge/Python-stdlib-3776AB?logo=python&logoColor=white)](./server.py)
[![HTML](https://img.shields.io/badge/Frontend-HTML%2FCSS%2FJS-E34F26?logo=html5&logoColor=white)](./index.html)

AI glyph-assembly posters from Huai Su’s *Thousand Character Classic in Great Cursive*. Type a few Chinese characters; the page composes a downloadable cursive poster from transparent glyph stamps, with optional calligraphy copy via `mimo-v2.5`.

## Quickstart

Poster rendering is pure frontend—open `index.html` in a browser.

For the optional AI explain API, prepare a `dist/` directory with the static site files (`index.html`, `styles.css`, `script.js`, `assets/`, `data/`; `server.py` serves only from `dist/`), then start:

```bash
MIMO_API_KEY=... MIMO_BASE_URL=https://token-plan-cn.xiaomimimo.com/anthropic MIMO_MODEL=mimo-v2.5 python3 server.py
```

Defaults: `HOST=0.0.0.0`, `PORT=8000`. See `.env.example`. Health check: `GET /health`. Explain endpoint: `POST /api/explain`.

## Features

- **Cursive posters**: 2–24 Chinese characters, vertical layout as square or story formats, Canvas PNG export
- **Share styles**: Xuan paper / ink rubbing / cinnabar
- **AI explain**: server proxies `mimo-v2.5` for short calligraphy notes
- **Provenance**: each glyph shows page and coordinates from the source metadata
- **Missing glyphs**: offline synthetic placeholders for the first version

## Data source

Master copy: Tang Huai Su, *Thousand Character Classic in Great Cursive*, Ming print after Yu Zijun’s engraving (Chenghua 6). This repo keeps web-ready page images and coordinate metadata only; the original upload PDF is not part of the published package.

## Layout

| Path | Role |
| --- | --- |
| `index.html` / `script.js` / `styles.css` | Poster studio UI |
| `data/` | Glyph coordinate metadata |
| `assets/` | Page images used for stamps |
| `server.py` | Static `dist/` server + `/api/explain` |
| `tools/extract_glyphs.py` | Glyph extraction helper |
| `.env.example` | `MIMO_API_KEY` / `MIMO_BASE_URL` / `MIMO_MODEL` |

## Boundaries

- AI explain needs `MIMO_API_KEY` (or `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` fallbacks accepted by `server.py`).
- Without `dist/`, `server.py` cannot serve the frontend; opening `index.html` directly still works for local poster composition.

## License

MIT. See [LICENSE](./LICENSE).
