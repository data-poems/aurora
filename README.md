# AURORA

[View the visualization](https://dr.eamer.dev/datavis/poems/aurora/)

I visualize a fixed January 20, 2026 aurora power-history snapshot as animated SVG streamlines. The bundled data covers 00:00 through 05:55 UTC; the page does not fetch current readings.

## Features

- **Animated streamlines**: Sine waves with randomized phases and amplitudes
- **Power encoding**: Northern hemispheric power controls color, thickness, opacity, and the range of wave amplitudes
- **Color range**: Aurora green (#00ff6a) to magenta (#ff38c7)
- **Interactive**: Hover to see timestamps, northern and southern power, and activity labels; click a line to pin its tooltip
- **Time markers**: Hourly UTC labels, with earlier records at the top

## Technical Stack

- **D3.js v7**: Data-driven rendering, loaded from `d3js.org`
- **SVG**: Vector graphics for smooth scaling
- **Space Grotesk and DM Mono**: Fonts loaded from Google Fonts

D3 and the fonts are third-party dependencies loaded remotely, not vendored in this repository. The page also loads GoatCounter analytics from `stats.dr.eamer.dev`. Rendering requires network access to D3; fonts fall back to local sans-serif and monospace fonts if unavailable.

## Files

- `index.html` - Complete single-file application
- `data/ovation.json` - Bundled power-history snapshot attributed to NOAA
- `social-card.png` - Open Graph image

## Data Structure

The bundled file is an array of records in this format:
```json
[
  {
    "time_tag": "2026-01-20 00:00:00",
    "north_power": 21.0,
    "south_power": 19.0,
    "activity": "Active",
    "intensity": 0.21
  }
]
```

`time_tag` is interpreted as UTC, and both power fields are in gigawatts (GW). Tooltips display `activity` as supplied in the file. The renderer computes its own intensity from `north_power`; it does not use the stored `intensity` field.

## Local Development

From the repository root, serve the static files with Python 3:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`. There is no build step or package installation.

## Data Source

The existing source attribution points to [NOAA Space Weather Prediction Center's hemispheric power feed](https://services.swpc.noaa.gov/text/aurora-nowcast-hemi-power.txt) and [Ovation Aurora Model](https://www.swpc.noaa.gov/products/aurora-30-minute-forecast). The repository includes no original download, retrieval timestamp, or processing script documenting how the bundled JSON was derived.

## Current Limits

The snapshot is static and mostly sampled every five minutes, with no record at 00:55 UTC. Line motion is decorative, not a physical simulation or a forecast of where auroras are visible. The header shows northern power from the final bundled record. Colors and intensity saturate at higher power values, and randomized wave heights do not provide an exact power scale.

## License

MIT. See [LICENSE](LICENSE).
