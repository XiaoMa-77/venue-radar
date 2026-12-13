# Venue Radar

[![CI](https://github.com/XiaoMa-77/venue-radar/actions/workflows/ci.yml/badge.svg)](https://github.com/XiaoMa-77/venue-radar/actions/workflows/ci.yml)
[![Deploy Pages](https://github.com/XiaoMa-77/venue-radar/actions/workflows/pages.yml/badge.svg)](https://xiaoma-77.github.io/venue-radar/)
[![Daily Sync](https://github.com/XiaoMa-77/venue-radar/actions/workflows/sync.yml/badge.svg)](https://github.com/XiaoMa-77/venue-radar/actions/workflows/sync.yml)
[![Release](https://img.shields.io/github/v/release/XiaoMa-77/venue-radar)](https://github.com/XiaoMa-77/venue-radar/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[中文](README.md) · [English](README_EN.md) · [Live Site](https://xiaoma-77.github.io/venue-radar/) · [Mobile Preview](docs/board-mobile.png) · [Design](DESIGN.md) · [Changelog](CHANGELOG.md)

**A single-page conference & journal deadline dashboard for AI, Robotics, VLN, GNN, MAPF, and Machine Learning — with CCF 7th-edition rankings, customizable institutional tier mappings, dual-timezone countdowns, and automated daily sync.**

![Venue Radar desktop dashboard](docs/board.png)

## Highlights

- **Clear Confidence Badges**: Distinguishes `Official` (extracted from official CFP pages), `Tracked` (synced from `ccfddl/ccf-deadlines`), and `Estimated` (historical cadence). Always double-check the linked official CFP before submission.
- **Timezone-Aware Countdowns**: Displays both original AoE / venue timezone and Beijing Time (UTC+8), separating abstract and full-paper deadlines.
- **Dual-Mode Architecture**: Works out-of-the-box as a zero-backend static site (GitHub Pages + daily GitHub Actions sync at 09:00 UTC+8), or pairs with the optional Flask backend for on-demand refresh and LLM-assisted CFP verification.
- **Customizable Tier Mapping**: Includes CCF 7th-edition classification and configurable graduate-requirement tier mappings in `data/venues.json`.

## Quick Local Preview

```bash
git clone https://github.com/XiaoMa-77/venue-radar.git
cd venue-radar
python -m http.server 8000
# Open http://localhost:8000
```

> Do not open `index.html` directly via `file://` — the dashboard fetches `data/venues.json` over HTTP.

## Deployment

### Option 1: Static Hosting (GitHub Pages / Vercel / Nginx)

Serve the repository root directly. On GitHub, go to **Settings -> Pages -> Source: GitHub Actions** and run `deploy-pages`. Combined with `.github/workflows/sync.yml`, deadlines stay up to date automatically every day.

### Option 2: Self-Hosted with Sync Backend

```bash
cd venue-radar/server
pip install -r requirements.txt
cp .env.example .env      # Optional: add MiniMax / OpenAI-compatible API key
python app.py             # Serves static UI + POST /api/sync on 0.0.0.0:8787
```

For production, run with a single worker to avoid sync lock contention:

```bash
gunicorn -w 1 -b 0.0.0.0:8787 app:app
```

## Sync Pipeline

```text
Daily GitHub Actions / POST /api/sync
  ├─ 1. CCFDDL (github.com/ccfddl/ccf-deadlines) -> "Tracked" confidence
  ├─ 2. Official CFP extraction (optional LLM via server/.env) -> "Official" confidence
  └─ 3. Atomic write to data/venues.json (official entries are never overwritten by lower-priority sources)
```

Invalid timestamps or missing timezone offsets are rejected automatically; changes are written atomically and logged in `meta.syncLog` (last 50 updates).

## Testing & Verification

All tests run offline with mocked network/LLM calls:

```bash
pip install -r server/requirements.txt
bash scripts/verify.sh
```

Or run backend and frontend suites individually:

```bash
python -m unittest discover -s tests -p 'test_*.py' -v
node --test tests/js/*.test.js
```

## Project Structure

```text
venue-radar/
├── index.html             # Single-page dashboard
├── assets/                # Stylesheet & countdown/filter logic (vanilla JS)
├── data/venues.json       # Single source of truth (31 curated venues)
├── server/                # Optional Flask backend & CCFDDL/CFP sync engine
├── tests/                 # Python sync/data/Flask tests + Node frontend tests
├── scripts/verify.sh      # One-command offline verification script
└── .github/workflows/     # CI, GitHub Pages deploy, and daily sync
```

## License & Disclaimer

[MIT License](LICENSE) © 2026 XiaoMa-77. Deadlines and venue rankings may change without notice; always verify against the official Call for Papers before submitting.
