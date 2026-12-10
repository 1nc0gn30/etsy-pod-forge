<div align="center">

# Etsy POD Forge (v2.7.0)

**Local 300-DPI print-on-demand canvas generator, lifestyle mockup compositor, 13-tag Etsy SEO and margin studio, and 6-tool stdio MCP server.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Python >=3.10](https://img.shields.io/badge/Python-%3E%3D3.10-blue?style=flat-square)](pyproject.toml)
[![Version 2.7.0](https://img.shields.io/badge/Version-2.7.0-yellow?style=flat-square)](package.json)
[![MCP 6 tools](https://img.shields.io/badge/MCP-6_tools-lightgrey?style=flat-square)](src/etsy_pod_forge/mcp_server.py)

| Cadres | Prompt recipes | MCP tools | Loopback default |
| --- | --- | --- | --- |
| 5 cadres, 300 DPI | 53 recipes | 6 stdio tools | `127.0.0.1:8107` |

![Etsy POD Forge hero banner](assets/hero-banner.svg)
![Etsy POD Forge workstation banner](banner.png)

</div>

## 30-Second Quickstart

```bash
# 1. Start the workstation and REST API on 127.0.0.1:8107
python3 server.py --host 127.0.0.1 --port 8107
# Alternatives from package.json: npm start | npm run serve:public

# 2. Open the workstation
# http://127.0.0.1:8107 (append ?theme=light|dark&embed=1 to pin theme/embed)

# 3. Synthesize an Etsy listing as JSON
etsy-pod-forge listing --cadre apparel --title "Grandma's Garden" --offsite-ads-rate 0.12 --json

# 4. Run the test suite
PYTHONPATH=src pytest -q tests/
```

```mermaid
flowchart LR
    CLI["CLI: bin/etsy-pod-forge<br/>generate · mockup · listing<br/>prompts · serve · status<br/>desktop · mcp · test"]
    TUI["TUI: bin/etsy-pod-forge-tui<br/>--once · --json"]
    MCP["MCP stdio server<br/>6 tools · JSON-RPC 2.0"]
    SRV["ForgeServer<br/>src/etsy_pod_forge/server.py<br/>127.0.0.1:8107"]
    ENG["Engines<br/>canvas · mockup<br/>listing · prompts"]
    UI["Workstation UI<br/>public/index.html<br/>?theme=light|dark&embed=1"]
    CLI --> SRV
    TUI --> SRV
    MCP --> ENG
    SRV --> ENG
    SRV --> UI
```

## What It Does

Etsy POD Forge is a local Python 3 + Pillow workstation at `http://127.0.0.1:8107`, paired with a Zoth Studio v2 route (`/tools/etsy-pod-forge`), CLI, Braille TUI, and a JSON-RPC 2.0 stdio server for the Model Context Protocol:

- **5 print-on-demand cadres**:
  - `apparel` — `4500 × 5400 px` @ 300 DPI (`$34.99` retail / `$12.50` base COGS · Printify BP `#638` Provider `#29` · Gelato Heavyweight Crewneck)
  - `mugs` — `2000 × 2000 px` @ 300 DPI (`$21.99` retail / `$6.80` base COGS · Printify BP `#68` Provider `#26` · Gelato 15oz Ceramic Mug)
  - `totes` — `3600 × 3600 px` @ 300 DPI (`$24.99` retail / `$7.20` base COGS · Printify BP `#1090` Provider `#3` · Gelato Heavyweight Cotton Tote)
  - `wall_art` — `4500 × 6000 px` @ 300 DPI (`$29.99` retail / `$8.50` base COGS · Printify BP `#49` Provider `#29` · Gelato 18×24 Archival Matte)
  - `crafting` — `3600 × 3600 px` @ 300 DPI (`$18.99` retail / `$4.20` base COGS · Printify BP `#554` Provider `#29` · Gelato Spiral Pattern Guide)
- **300-DPI canvas and lifestyle mockup engines**: transparent RGBA print canvases (`CanvasGenerator`) composited onto 1400×1400 / 1600×1200 lifestyle scenes (`MockupEngine`).
- **2026 Etsy fee and Offsite Ads margin engine**: `$0.20` listing fee, `6.5%` transaction fee (item + buyer shipping), `3% + $0.25` US payment processing, and `0%`, `12%` (`>= $10k/yr`), `15%` (`< $10k/yr`) Offsite Ads tiers, with net profit, margin %, ROI %, and exact break-even price.
- **140-char title and 13-tag synthesizer + master ZIP export**: compliant listing metadata bundled as `{cadre}_print_canvas.png`, `{cadre}_lifestyle_mockup.jpg`, `listing_details.txt`, and `listing_data.json` via `GET` and `POST /api/export-kit`.
- **53-recipe curated prompt vault**: filterable by cadre and keyword across Midjourney v6.1 / Flux.1 specifications.
- **Dual-theme workstation UI**: Editorial Ivory light mode and Obsidian Gold dark mode (`?theme=light|dark&embed=1`, toggle button, `prefers-color-scheme`). All styles and fonts are local: zero Google Fonts, zero external CDN requests, and no Google Material 3 dependency.

## How It Works

1. **Loopback HTTP server (`src/etsy_pod_forge/server.py`)**:
   - Binds to `127.0.0.1:8107` by default (`--host` / `--port`; `ZOTH_BIND_HOST` override for the CLI).
   - Validates the loopback `Host` header (`403 Forbidden`), enforces an exact-port `Origin` allowlist (`127.0.0.1:<port>`, `localhost:<port>`, `[::1]:<port>`, plus `:3000` for Studio; rejects suffix spoofs such as `:81070` with `403` + `Vary: Origin`), sends all 4 security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Content-Security-Policy`), caps request bodies at `1 MiB` (`413`), applies strict JSON/type validation (`400`), disables directory listings (`403`), and restricts `cadre` keys to a whitelist (no Zip-Slip / header injection).
   - Makes zero unsolicited background network calls.
2. **REST API** (base `http://127.0.0.1:8107`; `GET`/`HEAD` where listed):

| CLI command | REST endpoint | Purpose |
| --- | --- | --- |
| `etsy-pod-forge serve --port 8107 [--host 127.0.0.1]` | `GET /` | Start / open the workstation UI |
| `etsy-pod-forge --status [--json]` · `status [--port N] [--json]` | `GET /health` · `GET /api/health` · `GET /api/stats` | Daemon health and counters (canvases, mockups, listings, kits, uptime) |
| `etsy-pod-forge generate --cadre apparel --preview --out apparel_canvas.png [--title T] [--subtitle S] [--names A,B] [--json]` | `POST /api/generate-canvas` | 300-DPI RGBA canvas PNG (+ base64 preview) |
| `etsy-pod-forge mockup --cadre mugs --color white --out mug_mockup.jpg [--json]` | `POST /api/generate-mockup` | Lifestyle mockup JPEG (+ base64 preview) |
| `etsy-pod-forge listing --cadre apparel [--title T] [--names N] [--retail R] [--cost C] [--shipping-charged S] [--shipping-cost S] [--offsite-ads-rate 0\|0.12\|0.15] [--json]` | `POST /api/generate-listing` | 140-char title, 13 tags (each `<= 20` chars), SEO score, 2026 margin math |
| — | `POST /api/calculate-margins` · `POST /api/compare-margins` | Fee/margin math for one cadre or side-by-side |
| — | `GET / POST /api/export-kit` | Master ZIP: canvas PNG + mockup JPG + `listing_details.txt` + `listing_data.json` |
| `etsy-pod-forge prompts [--cadre wall_art] [--search Q] [--limit 5] [--json]` | `GET /api/prompts` · `GET /api/cadres` | Prompt vault search and cadre catalog |
| `etsy-pod-forge desktop [--port 8107] [--dry-run]` | `GET /` | Print or open the workstation URL |
| `etsy-pod-forge mcp` · `python3 -m etsy_pod_forge.cli mcp` · `npm run mcp` | `GET /api/mcp/tools` | 6-tool stdio server catalog (tools below) |
| `etsy-pod-forge test` · `npm test` | — | `PYTHONPATH=src pytest -q tests/` |
| `etsy-pod-forge-tui --once [--json] [--port 8107]` | `GET /health` | Unicode U+2800 Braille telemetry snapshot |

### Registered Model Context Protocol tools (6)

1. `pod_list_cadres` — 5 POD cadres, 300-DPI dimensions, default pricing, Printify blueprint/provider IDs, Gelato v4 UIDs
2. `pod_generate_canvas` — 300-DPI RGBA print-ready PNG metadata + base64 preview
3. `pod_generate_mockup` — 1400×1400 / 1600×1200 lifestyle mockup JPEG + base64 preview
4. `pod_synthesize_listing` — 140-char title, 13 unique `<= 20`-char tags, SEO score, description, 2026 margin math
5. `pod_calculate_margins` — 2026 Etsy fees (`0%` / `12%` / `15%` Offsite Ads), shipping, net profit, ROI %, break-even price
6. `pod_search_prompts` — search/filter the 53-recipe prompt vault by cadre and keyword

## Running Tests

```bash
PYTHONPATH=src pytest -q tests/
python3 scripts/verify_ui.py   # npm run test:ui — workstation UI checks
```

<details>
<summary>Repository tree</summary>

```text
etsy-pod-forge/
├── assets/hero-banner.svg
├── banner.png
├── bin/
│   ├── etsy-pod-forge        # CLI launcher (generate, mockup, listing, prompts, serve, status, desktop, mcp, test)
│   └── etsy-pod-forge-tui    # Braille TUI telemetry monitor (--once, --json)
├── electron/
├── public/
│   ├── index.html            # Dual-theme workstation (?theme=light|dark&embed=1)
│   ├── forge_engine.js
│   └── assets/
├── prompts/
├── scripts/verify_ui.py
├── server.py                 # Root launcher: python3 server.py --host 127.0.0.1 --port 8107
├── src/etsy_pod_forge/
│   ├── server.py             # ForgeServer: loopback HTTP + REST API
│   ├── cli.py                # etsy-pod-forge CLI
│   ├── mcp_server.py         # 6-tool stdio server (Model Context Protocol, JSON-RPC 2.0)
│   ├── canvas_generator.py
│   ├── mockup_engine.py
│   ├── listing_synthesizer.py
│   └── prompt_vault.py       # 53 curated recipes
├── tests/
└── package.json · pyproject.toml · netlify.toml
```

</details>

## Support & Attribution

- **License**: [MIT](LICENSE).
- **100% Free & Open-Access** — no paywalls or license locks.
- Optional support: [Buy Us a Coffee (Stripe)](https://buy.stripe.com/3cIfZg27PdKo2D64Ocfw40X) · Solana tip: `GG2eQbVh8ut1BK6j1A2tz7pSySdLpD38BgyEhGcxdXoK`
- **Engineered by Neal Frazier Tech (@1nc0gn30) • NullAI Platform** · [GitHub](https://github.com/1nc0gn30/etsy-pod-forge) · [nullai.tech](https://nullai.tech)
