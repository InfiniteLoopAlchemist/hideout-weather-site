# Integrating MapLibre GL Leaflet with PMTiles and Custom Label Styling

## Setting Up MapLibre GL in a Leaflet Map

To use MapLibre GL JS inside a Leaflet map, install the `@maplibre/maplibre-gl-leaflet` plugin (along with Leaflet and MapLibre GL). This plugin lets you add a MapLibre GL vector tile layer onto a Leaflet map. For example, after creating a Leaflet map, you can initialize the MapLibre GL layer like so:

```javascript
// Create a Leaflet map
const map = L.map("map").setView([38.912753, -77.032194], 15);

// Add a MapLibre GL layer to Leaflet
const glLayer = L.maplibreGL({
  style: "path/to/your/style.json"  // or a Mapbox/MapTiler style URL or JSON object
}).addTo(map);
```

This uses the `L.maplibreGL({...}).addTo(map)` call provided by the plugin, similar to the Mapbox GL Leaflet binding. Once added, you can access the underlying MapLibre Map instance via `glLayer.getMaplibreMap()` to call MapLibre GL JS API methods if needed.

### Installation

In an Electron context using a bundler, import the necessary modules in your code. For example:

```javascript
import L from 'leaflet';
import 'maplibre-gl';               // ensure MapLibre GL is loaded
import 'maplibre-gl-leaflet';       // registers L.maplibreGL plugin
```

Make sure to include the MapLibre GL CSS as well (either via import or a link tag). If using script tags in a webpage, include Leaflet JS/CSS, MapLibre GL JS/CSS, then the plugin script as documented.

## Loading Vector Tiles with PMTiles (Offline)

### What is PMTiles

PMTiles is a single-file format for vector (or raster) tiles, designed for easy offline use or cloud hosting without a tile server. To use a PMTiles source in MapLibre GL, you need to register a custom protocol and provide the PMTiles URL in the style.

### 1. Add the PMTiles protocol handler

Install the pmtiles library (`npm install pmtiles`). Then, in your code, initialize the protocol and register it with MapLibre GL:

```javascript
import maplibregl from 'maplibre-gl';
import { Protocol } from 'pmtiles';

// ... inside your initialization code:
const protocol = new Protocol();
maplibregl.addProtocol('pmtiles', protocol.tile);
```

This uses MapLibre's global `addProtocol` API to add a custom scheme. Here we add the "pmtiles" scheme, using the handler provided by the PMTiles library. (Later, if needed, it can be removed with `maplibregl.removeProtocol("pmtiles")` to clean up.)

### 2. Reference the PMTiles source in your map style

In the MapLibre style JSON (or style object), add a vector source with a URL that uses the `pmtiles://` protocol. For example:

```json
{
  "version": 8,
  "sources": {
    "protomaps": {
      "type": "vector",
      "url": "pmtiles://https://example.com/path/yourfile.pmtiles",
      "attribution": "© OpenStreetMap contributors"
    }
  },
  "layers": [ ... ]
}
```

Notice the "url" is prefixed with `pmtiles://` followed by the HTTP(S) URL of the .pmtiles file. The PMTiles plugin intercepts this and performs range requests within the PMTiles archive.

### Local File Storage

If your PMTiles file is stored locally, you have a couple of options:

1. **Serve it via a local URL**: For example, in development you could serve the file on a local server (or use Electron's ability to serve files). Then use `pmtiles://http://localhost:PORT/yourfile.pmtiles` as the URL. In one example, a developer assembled the URL dynamically to point to the current host where the file was being served. The PMTiles protocol works over HTTP/HTTPS, so a `file://` path may not load directly in the browser context. Serving the file via an internal server or using the app's origin is recommended. (In an Electron app, you could use the app's file system APIs to read the PMTiles, but using the provided protocol is simpler if you can expose it via a URL.)

2. **Preload the PMTiles into the protocol (advanced)**: The PMTiles library also supports adding a file directly. For non-HTTP sources, you can use `protocol.add(yourFileOrArrayBuffer)` if you have the file data, and refer to it by a special name. (Refer to the PMTiles docs for the exact usage of `Protocol.add()` and `PMTiles.PMTiles()` for local files.) However, the simplest approach is usually hosting it via an accessible URL.

When you use `pmtiles://` in the style, MapLibre will automatically set the appropriate minzoom/maxzoom based on the archive metadata, and fetch vector tiles from the PMTiles file.

## Customizing Map Style with Custom Fonts and Dynamic Labels

Now that your map is loading vector tiles, you can style the map's layers (especially labels for cities) with custom fonts, colors, and sizes. This involves two main parts: (a) making the custom font glyphs available to MapLibre GL, and (b) defining style rules (or dynamic code) for text color and size.

### Using Custom Fonts in MapLibre GL

MapLibre GL JS uses glyph PBFs (binary glyph bundles) for fonts rather than directly using system TTF/OTF files. This means your custom TTF font files must be converted into the format MapLibre expects. Specifically, you need a URL template in the style's "glyphs" property pointing to `{fontstack}/{range}.pbf` files. Each fontstack is essentially the font name (or combination of fonts) used in your style.

#### Steps to include a custom font:

1. **Generate PBF glyphs from the TTF**: You can use the MapLibre Font Maker tool to do this easily. The MapLibre project provides a web tool (maplibre.org/font-maker) where you upload your .ttf font and it outputs a ZIP of PBF glyph files. This tool uses the open-source font-maker library under the hood to create the necessary `{range}.pbf` files for each Unicode range of the font. Alternatively, you could use command-line tools like Mapbox's genfontgl or others, but the Font Maker web app is convenient.

2. **Host the glyph PBFs and reference them in the style**: Decide where to put the generated font PBF files. In an Electron app, you might bundle them in a directory or serve them from local assets. For example, if you have a folder `assets/fonts/MyCustomFont/0-255.pbf` (and other ranges as generated), you could use a file URL or local server URL to point to them. Set the "glyphs" property in your style JSON to that location. For instance:

```json
"glyphs": "app://local/fonts/{fontstack}/{range}.pbf"
```

(The scheme `app://local` here is hypothetical – you can use an appropriate URL that your app can serve. If using a file path, ensure it's accessible; in a browser context `file://` might have restrictions.)

The key is that when MapLibre needs glyphs for a font, it will replace `{fontstack}` in the URL with the font name and `{range}` with the range of characters. For example, if your style uses `"text-font": ["VT323"]`, it will request something like `.../VT323/0-255.pbf`. Make sure your host structure and naming match exactly (spaces in font names are URL-encoded, etc.).

3. **Declare the font in the style layers**: In your style's layers, use the "text-font" layout property to list your custom font name. For example:

```json
"layout": {
  "text-field": ["get", "name"],
  "text-font": ["VT323"], 
  "text-size": 12,
  ...
}
```

MapLibre will then load the glyphs for "VT323" via the template above. If the glyphs files are in place, the text will render in that font. (Ensure the font names in the style exactly match the names used in the font PBF generation. They are usually the font's postscript name or family name used during conversion.)

In summary, prepare and host the font glyphs. The Protomaps docs note that "Fontstacks can be created with the font-maker tool" for use in MapLibre. If you don't host your own, you could use existing ones: for example, Protomaps provides a set of font glyphs (Noto Sans etc.) on their CDN which can be referenced directly. In your case, since you have a list of eclectic display fonts (VT323, Bangers, Luckiest Guy, etc.), you'll need to generate those and point your style to them.

### Dynamic Label Profiles (Rotating Font and Color)

You mentioned having "profiles that have a font and text color" which can change every 15 minutes, and that this should not be hard-coded but configurable. This implies you want to periodically update the map's label style to use a different font and color from a predefined set. Here's how you can achieve this:

1. **Define the profiles in a config or settings file/structure**. For example, an array of objects like:

```javascript
const labelProfiles = [
  { font: "VT323", color: "#FFFFFF" },
  { font: "Bangers", color: "#FFD700" },
  { font: "Luckiest Guy", color: "#90EE90" },
  // ... etc.
];
```

These can even be loaded from a JSON settings file so that you can change them without altering code.

2. **Apply a profile to the map style**: When you need to update the font or color, use MapLibre GL JS API to change the layer properties. For the city labels layer (assuming you know the layer ID or filter that targets city names), you would do something like:

```javascript
const map = glLayer.getMaplibreMap();  // MapLibre Map instance
map.setLayoutProperty('city-labels-layer-id', 'text-font', [profile.font]);
map.setPaintProperty('city-labels-layer-id', 'text-color', profile.color);
```

The `setLayoutProperty` and `setPaintProperty` calls let you change style properties at runtime. In this case, 'text-font' (a layout property) is updated to the new font (wrapped in an array as required by style spec), and 'text-color' (a paint property) is updated to the new hex color. MapLibre will re-render the labels with the new style. (Ensure the font's glyphs are loaded; if you switch to a font that wasn't previously used, MapLibre will request the glyph PBFs on the fly via the glyphs URL.)

3. **Cycle the profiles on a timer**: Use `setInterval` or a similar mechanism to rotate through the profiles list every 15 minutes (900,000 ms). For example:

```javascript
let profileIndex = 0;
setInterval(() => {
  profileIndex = (profileIndex + 1) % labelProfiles.length;
  const newProfile = labelProfiles[profileIndex];
  // update the map style
  map.setLayoutProperty('city-labels', 'text-font', [ newProfile.font ]);
  map.setPaintProperty('city-labels', 'text-color', newProfile.color);
}, 15 * 60 * 1000);
```

This way, the font and color change automatically. Because this is not hard-coded into the style JSON, you can easily adjust the profiles array from a config or settings UI. (Alternatively, one could generate a new style JSON every 15 minutes, but that would reload the whole style. Using the API as above is more efficient for just changing colors/fonts on the fly.)

#### Handling font size differences

The list of fonts you provided shows each with a numerical factor (e.g., Bangers: 1.8, Frijole: 0.85, etc.), which likely indicates some fonts appear larger or smaller at the same base size. You can account for this by adjusting the text-size when you switch fonts. For instance, if "Bangers" needs to be 1.8x the base size (or rather it "runs large" so you want to scale it down), you could predefine that factor and multiply the text-size accordingly. One approach is to store a map of font scale adjustments:

```javascript
const fontScale = {
  "VT323": 1.05,
  "LevelUp": 1.065,
  "Rubik Mono One": 0.9,
  "Sigmar One": 1.0,
  "Rammetto One": 1.0,
  "Bangers": 1.8,
  "Luckiest Guy": 1.4,
  "Creepster": 1.8,
  "Grandstander": 1.5,
  "Bowlby One SC": 1.2,
  "Black Ops One": 1.2,
  "Finger Paint": 1.3,
  "Knewave": 1.3,
  "Frijole": 0.85,
  "Cherry Swash": 1.05,
  "Barrio": 1.4,
  // ... etc
};
```

Then when switching fonts, also do:

```javascript
const baseSize = 12; // whatever your default city label size is
const scale = fontScale[newProfile.font] || 1.0;
map.setLayoutProperty('city-labels', 'text-size', baseSize * scale);
```

This way each font appears at an appropriate relative size without manual intervention. (If your text-size is set by an expression based on zoom, you'd need to update that expression accordingly. For dynamic simplicity, you might use a stop or expression that multiplies by a variable, but MapLibre doesn't support arbitrary variables in style; so setting the computed size directly as above is straightforward.)

## Sizing City Labels by Population

To make city labels' text size reflect the population of the city (small town vs large city), you can use data-driven styling with expressions in the style JSON. This requires that your vector tiles for places include a population attribute. If you are using the Protomaps dataset (or similar), the places layer does include a population field for cities, as well as a place type and perhaps a rank. For example, Protomaps documentation shows the places layer contains keys like population and capital for city features.

Assuming your vector tile source has a numeric population property on each city feature (or at least a classification like small/medium/large city), you can write an expression for the text-size layout property of that layer. MapLibre's style spec supports step or interpolate expressions to change values based on data. Here are a couple of approaches:

### Using step

Define thresholds for population ranges. For instance:

```json
"text-size": [
  "step", ["get", "population"],
  12,                    // default size for very small places (if population is 0 or not present)
  50000,  14,            // if population >= 50k, use 14px
  200000, 16,            // if population >= 200k, use 16px
  1000000, 20            // if population >= 1M, use 20px
]
```

This expression reads: start with 12, then at population 50,000 step up to 14, at 200k step to 16, at 1M step to 20. You can adjust the breakpoints and sizes as needed. Cities with population between 50k and 200k get 14px, between 200k and 1M get 16px, above 1M get 20px, etc.

### Using interpolate

If you want a smooth ramp (gradual size increase), you can do:

```json
"text-size": [
  "interpolate", ["linear"], ["get", "population"],
  0, 10,
  100000, 14,
  1000000, 18
]
```

This will interpolate text size linearly between the given points (so a city of 500k pop would be somewhere between 14 and 18 px). For simplicity, the step approach is usually fine for bucketed categories.

If your data doesn't have a direct population field but has a rank or class (e.g., OSM place=city/town/village or a size rank), you can use that instead. For example, some tiles might have `pmap:kind = city` plus population or a separate `scale_rank`. In the absence of actual population, you could map e.g. "place" == "city" vs "town" to different sizes. But since you have a locations.db with population info, ideally you want that info in the tile data.

### Using your locations.db

If the locations database contains population figures for each city, you would need to get that data into the map rendering pipeline. MapLibre GL style expressions can't directly query an external SQLite; the data has to be part of the source. If you generated the PMTiles yourself, consider adding a population property to each city feature (perhaps done already). If not, you might cross-reference on the fly, but that typically requires a separate data source or a custom solution. The straightforward method is to rely on the tile's data itself. Given that Protomaps (and other sources) do include population for cities, it's likely already available for styling.

### Example

Suppose your city labels layer is called "place-city-labels". In your style JSON, you'd do:

```json
{
  "id": "city-labels",
  "source": "protomaps",
  "source-layer": "places",
  "filter": ["==", "place", "city"],
  "type": "symbol",
  "layout": {
    "text-field": ["get", "name"],
    "text-font": ["LevelUp"],             // or whichever font (this can be overridden dynamically)
    "text-size": [
      "step", ["get", "population"],
      12,        10000, 13,
      100000, 15,
      1000000, 18
    ],
    "text-anchor": "center"
  },
  "paint": {
    "text-color": "#FFC107"
  }
}
```

In this hypothetical example, cities under 10k pop get 12px text, over 10k get 13px, over 100k -> 15px, over 1M -> 18px. You can classify "towns" (place=town) similarly but with smaller sizes, etc. The key is using `["get", "population"]` in an expression to drive the value. MapLibre will evaluate that for each feature's data. This is precisely the kind of data-driven styling MapLibre supports (and one of the advantages of vector tiles).

Finally, ensure that your text color is also set appropriately. If you want the city name labels to use the color from the profile settings, you might initially set a default color in the style (as above) but then override it via `setPaintProperty` as described. You could also theoretically use an expression to pull color from data, but since your colors are coming from a profile that changes, it's better to do it in code. Simply call `map.setPaintProperty('city-labels', 'text-color', newColor)` whenever the profile changes.

## Summary and References

By combining MapLibre-Leaflet integration (for the vector map in Leaflet), PMTiles (for offline tile data access), and MapLibre GL style techniques (for custom fonts and data-driven styling), you can achieve the desired map functionality. In practice:

1. **Initialization**: Use `L.maplibreGL(...)` to add the MapLibre layer to Leaflet.
2. **PMTiles**: Register the protocol and point your style source to the PMTiles URL. For local files, ensure they are accessible via a URL scheme or use the PMTiles library's ability to add local files.
3. **Fonts**: Convert TTF fonts to PBF glyphs (using MapLibre font-maker) and host them. Set the style's "glyphs" template to their location, and list your custom font in the layer's text-font.
4. **Dynamic font/color**: Keep a list of font/color profiles and periodically update the label layer using setLayoutProperty/setPaintProperty (MapLibre allows dynamic style updates at runtime).
5. **Population-based size**: Leverage the population attribute in your tiles to conditionally set text-size via an expression in the style. Protomaps vector tiles include a population field for place features, which you can use in a step or interpolate expression to assign small/medium/large label sizes.

All these pieces together will allow you to render city labels with a custom look: cycling through different fonts and colors defined in profiles, and scaling the text size according to each city's population category, creating a rich, dynamic map display.

## Sources:

- MapLibre GL Leaflet plugin usage example
- MapLibre GL JS addProtocol for PMTiles (Protomaps documentation)
- Protomaps PMTiles + MapLibre integration guide (incl. glyphs and sprites info)
- Stack Overflow – generating custom font PBF glyphs with MapLibre font-maker
- Protomaps vector tile schema (places layer includes population)
- MapLibre GL dynamic style updates (e.g., switching language with setLayoutProperty)
- Simon Willison's blog on PMTiles – example of using local PMTiles URL (for reference)