# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static, single-page Leaflet map of workforce, education and training resources in Indiana's South Central Region 8 (Brown, Daviess, Greene, Lawrence, Martin, Monroe, Orange, Owen counties). Hosted on GitHub Pages (`.nojekyll` makes Pages serve files as-is): https://omvernekar11.github.io/region8-workforce-map/. Status: draft demo for the Region 8 Workforce Board.

There is no build step, package manager, linter or test suite. Leaflet 1.9.4 and the Inter font load from CDNs.

## Running locally

`index.html` loads its data with `fetch()`, so opening it via `file://` fails. Serve the directory:

```
python3 -m http.server 8000   # then open http://localhost:8000
```

## Architecture

Everything (HTML, CSS, JS) lives in `index.html`. Data lives in `data/`.

- **Config block** at the top of the script: `REGION_COUNTIES` (county names, must match `properties.name` in the GeoJSON and the `county` column in the CSV) and `CATEGORIES` (category name → pin color and letter). The `category` column in `data/locations.csv` must exactly match a key in `CATEGORIES`; unknown categories render a grey "?" pin and can't be toggled. If you change categories, update the README's list too.
- **Data flow**: `start()` fetches the GeoJSON and CSV in parallel, draws county outlines (Region 8 counties get labels and are stored in `countyLayers`), parses the CSV with the hand-written `parseCSV` (handles quoted fields/commas), then calls `render()` and `geocodeMissing()`.
- **`render()`** is the single redraw: it rebuilds markers, category counts and the sidebar list from `places`, filtered by the active category set and the county `<select>`. Call it after any state change.
- **Geocoding fallback**: rows with blank `latitude`/`longitude` are geocoded client-side via OpenStreetMap Nominatim (street address first, then city/zip fallback), rate-limited to ~1 request/sec, cached in `localStorage` under key `r8geo`, and flagged `approx` (popup shows a warning). A "Copy coordinates for the CSV" button exports `name,latitude,longitude` so the coordinates can be pasted back into the CSV permanently. Prefer filling coordinates in the CSV over relying on this.
- List items look up places by `name`, so location names in the CSV should be unique.
- All CSV values are passed through `esc()` before being inserted as HTML; keep doing that for any new fields.

## Data

`data/locations.csv` columns: `name, category, address, city, state, zip, county, latitude, longitude, phone, website, services, counties_served, source, last_verified`. The README is written for non-developers editing this CSV in the GitHub web UI, so keep the CSV format simple and backward-compatible.

`data/indiana-counties.geojson` is Census county boundaries (via us-atlas) for all of Indiana; non-Region-8 counties are drawn as faint context outlines.

## Source files

Rob King's source files for the location data are in `~/Documents/region8-source-files`:

- Pillars PDFs for Brown, Daviess, Greene, Lawrence, Monroe and Owen counties
- Resource guides for Martin and Orange counties (scans with handwritten partner edits)
- The Lawrence County resource map
- The Local Service Delivery System list of WorkOne offices
- The Owen County EDC site selector

Read them by path when needed. Never copy them into this repo or commit them.
