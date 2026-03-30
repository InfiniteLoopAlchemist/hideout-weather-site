# PMTiles Setup for Vector Map Tiles

⚠️ **IMPORTANT: You MUST download the map data file before the vector tiles will work!** ⚠️

This guide explains how to set up PMTiles for the LeafletRadar component to display all town labels with population-based sizing.

## What You Need

1. Download USA PMTiles file from one of these sources:
   - [Protomaps Daily Builds](https://maps.protomaps.com/builds/) - Download USA extract
   - [OpenMapTiles](https://openmaptiles.org/downloads/) - USA region
   - Generate your own using [Planetiler](https://github.com/onthegomap/planetiler) or [Tilemaker](https://github.com/systemed/tilemaker)

2. Place the PMTiles file in your app:
   ```
   hideout-weather/
   └── extraResources/
       └── map-tiles/
           └── usa.pmtiles  (5-10GB file)
   ```

## How It Works

The implementation includes:

1. **PMTiles Protocol Handler** (`src/server/modules/pmtilesProtocol.mjs`)
   - Registers `pmtiles://` protocol for serving local tiles
   - Handles HTTP range requests for efficient tile loading
   - No external server needed!

2. **MapLibre GL Integration** (`src/renderer/components/MapLibreTileLayer.tsx`)
   - Renders vector tiles with MapLibre GL
   - Dynamic styling based on app's text color
   - Population-based text sizing using Tailwind classes:
     - Small towns (< 10k): `text-xs` (12px)
     - Medium towns (10k-100k): `text-sm` (14px)
     - Large cities (> 100k): `text-lg` (18px)

3. **Dark Theme Style**
   - Dark background (#0a0a0a)
   - Minimal road visibility
   - All place labels shown (not just major cities)
   - Text color matches app settings
   - Updates automatically when profile switches

## Features

- **Offline Support**: Works without internet once PMTiles file is downloaded
- **All Towns Visible**: Shows every town/city, not just major ones
- **Dynamic Styling**: Respects app's text color and updates on profile change
- **Population-Based Sizing**: Larger cities get larger text
- **No API Keys**: Completely self-hosted, no rate limits
- **Commercial Use**: OpenStreetMap data with proper attribution

## Testing Different Locations

To test the population-based sizing:
1. Search for a large city (e.g., "New York, NY") - should show large text
2. Search for a medium town (e.g., "Ithaca, NY") - should show medium text
3. Search for a small town (e.g., "Halls, TN") - should show small text

All locations should be visible on the map, even tiny towns that don't appear on regular map services!

## Troubleshooting

If labels don't appear:
1. Check that `usa.pmtiles` exists in `extraResources/map-tiles/`
2. Check console for PMTiles protocol errors
3. Ensure the file path in MapLibreTileLayer matches your file location
4. Try zooming in/out - some labels only appear at certain zoom levels

## Attribution

The map displays "© OpenStreetMap contributors" attribution as required by the ODbL license.