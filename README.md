# India — State Investment Tracker

An interactive dashboard that maps where new projects and capital are landing across Indian states, built from public web, government portals, project databases and news.

**Live:** https://agoyal1271.github.io/india-investment-tracker/

## States covered
- **Madhya Pradesh** (Indore focus) — economic corridor, PM MITRA textile park, Super Corridor, metro, MMLP
- **Punjab** (Mohali / Ludhiana) — Investors' Summit 2026, Tata Steel, Rajpura IMC, Mohali IT hub
- **Haryana** (Gurugram / Hisar) — Make in Haryana 2026, Global City, Hisar airport, IMTs, data centres

## Features
- **Map of each state** with every project pinned by real location, color-coded by asset class; marker size scales with investment. Click a pin for details + source link.
- **Region switcher** (top-right) to jump between states.
- **Legend filter** — toggle asset classes on/off.
- **Project list** — click any item to fly the map to it.
- **Charts** — investment by project, and project mix by category.
- **Refresh** — reloads the latest scanned data.

## How the data updates
`data.js` holds the scanned data. It is refreshed by re-running the research sweep (via Claude) and rewriting the file — the dashboard then renders the new data on Refresh. A static page can't run live web searches itself, so scanning and viewing are deliberately separate.

## Stack
Plain HTML + [Leaflet](https://leafletjs.com) (maps) + [Chart.js](https://www.chartjs.org) (charts), both via CDN. No build step, no backend.

## Disclaimer
Figures are as-reported by public sources on the scan date and may be incomplete or change. This is research, **not investment advice** — verify on-ground before committing capital.
