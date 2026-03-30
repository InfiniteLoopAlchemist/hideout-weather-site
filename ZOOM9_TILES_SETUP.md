# Zoom Level 9 Vector Tiles Setup

This guide explains how to generate and use zoom level 9 vector tiles for the LeafletRadar basemap.

## Why Zoom Level 9?

- **Small file size**: Only 50-200MB (vs 10GB for all zoom levels)
- **Perfect for weather app**: Shows cities/towns at regional scale
- **Offline-first**: No internet required after initial setup
- **Fast loading**: Single zoom level means quick tile retrieval

## Prerequisites

You'll need one of these tools installed:

### Option A: Tippecanoe (Recommended)
```bash
# macOS
brew install tippecanoe

# Ubuntu/Debian
git clone https://github.com/mapbox/tippecanoe.git
cd tippecanoe
make -j
sudo make install
```

### Option B: PMTiles CLI
```bash
# Install via npm
and
# Or download binary from
# https://github.com/protomaps/go-pmtiles/releases
```

## Step 1: Generate Zoom Level 9 Tiles

### Method A: From GeoJSON (Tippecanoe)

1. Download city data with populations:
```bash
# Download US cities with population data
curl -o us-cities.geojson https://raw.githubusercontent.com/mapbox/geojson-vt/master/data/us-cities.json

# Or use Natural Earth data for more complete coverage
curl -o ne_cities.geojson https://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/cultural/ne_10m_populated_places.zip
# Then extract and convert the shapefile to GeoJSON
```

2. Generate MBTiles at zoom 9 only:
```bash
tippecanoe \
  -z9 -Z9 \
  -o usa_zoom9.mbtiles \
  --drop-densest-as-needed \
  --include=name,population,place \
  --layer=places \
  us-cities.geojson
```

3. Convert to PMTiles:
```bash
pmtiles convert usa_zoom9.mbtiles usa_zoom9.pmtiles
rm usa_zoom9.mbtiles  # Clean up intermediate file
```

### Method B: Extract from Protomaps (If you have access)

```bash
# Extract only zoom 9 for USA
pmtiles extract input.pmtiles usa_zoom9.pmtiles \
  --bbox=-125,24,-66,49 \
  --maxzoom=9 \
  --minzoom=9
```

### Method C: Using OpenStreetMap Data

1. Download USA extract from Geofabrik:
```bash
curl -o usa-latest.osm.pbf https://download.geofabrik.de/north-america/us-latest.osm.pbf
```

2. Use Tilemaker with custom config (create `config.json`):
```json
{
  "layers": {
    "places": {
      "minzoom": 9,
      "maxzoom": 9
    }
  }
}
```

3. Generate tiles:
```bash
tilemaker --input usa-latest.osm.pbf --output usa_zoom9.pmtiles --config config.json
```

## Step 2: Place Tiles in App

1. Create the directory if it doesn't exist:
```bash
mkdir -p extraResources/map-tiles
```

2. Move the generated file:
```bash
mv usa_zoom9.pmtiles extraResources/map-tiles/
```

3. Verify the file:
```bash
ls -lh extraResources/map-tiles/usa_zoom9.pmtiles
# Should show size between 50-200MB
```

## Step 3: Verify Installation

The app will automatically use these tiles when you launch it. The tiles include:
- All city and town names
- Population data for text sizing
- Basic geographic features (water, parks, roads)

## Customizing Tile Generation

### Include More Features
Add to tippecanoe command:
```bash
--include=name,population,place,class,admin_level
```

### Adjust Density
For more/fewer labels:
```bash
# More labels (larger file)
--drop-rate=0.5

# Fewer labels (smaller file)
--drop-rate=2
```

### Regional Subsets
Generate tiles for specific regions:
```bash
# Northeast only
--bbox=-80,40,-66,48

# California only  
--bbox=-124,32,-114,42
```

## File Size Expectations

- Full USA at zoom 9: 100-200MB
- Single state: 5-20MB
- Metro area: 1-5MB

## Troubleshooting

If labels don't appear:
1. Check that `usa_zoom9.pmtiles` exists in `extraResources/map-tiles/`
2. Verify file size is reasonable (50MB+)
3. Check browser console for PMTiles loading errors
4. Ensure zoom level is set to 9 in LeafletRadar

## Updating Tiles

To update with newer city data, simply regenerate the tiles following the same process and replace the file in `extraResources/map-tiles/`.