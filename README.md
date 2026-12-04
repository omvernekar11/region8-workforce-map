# region8-workforce-map

Interactive map of workforce, education and training resources in South Central Indiana (Region 8): Brown, Daviess, Greene, Lawrence, Martin, Monroe, Orange and Owen counties.

Built by Om Vernekar for the South Central Region 8 Workforce Board. **Status: draft demo.**

Live map: https://omvernekar11.github.io/region8-workforce-map/

## Files

| File | What it is |
|---|---|
| `index.html` | The map page. Leaflet map with a county filter, category toggles and a location list. |
| `data/locations.csv` | One row per location. Edit this file to add, fix or remove pins. |
| `data/indiana-counties.geojson` | Indiana county boundaries (US Census Bureau, via us-atlas). |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is. |

## Adding a location

Open `data/locations.csv`, click the pencil icon and add a row. Columns:

- `name`, `category`, `address`, `city`, `state`, `zip`, `county`
- `latitude`, `longitude`: optional. If blank, the map looks the address up (OpenStreetMap Nominatim) and marks the pin as approximate. Use the "Copy coordinates for the CSV" button on the map to fill these in permanently.
- `phone`, `website`, `services`, `counties_served`
- `source`: where the information came from
- `last_verified`: date someone confirmed it

`category` must match one of: `WorkOne office`, `Adult education`, `Higher education`, `High school / CTE`, `Workforce training`, `Job opportunities`, `Regional intermediaries`, `Union training center`, `Registered apprenticeship`.

## Data sources

- WorkOne offices: South Central Region 8 Workforce Board resources page (vinu.edu)
- Adult education: Indiana DWD adult education locations
- Other locations: county workforce and economic development resource maps provided by the Region 8 Workforce Board

Basemap: OpenStreetMap contributors and CARTO.
