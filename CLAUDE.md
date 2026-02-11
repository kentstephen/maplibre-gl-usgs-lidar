# MapLibre COPC LiDAR Project

## Repos
- **Fork (ours)**: https://github.com/kentstephen/maplibre-gl-usgs-lidar
- **Upstream**: https://github.com/opengeos/maplibre-gl-usgs-lidar
- Local path: `maplibre-gl-usgs-lidar/`
- Vite + TypeScript project

## Setup
```bash
cd maplibre-gl-usgs-lidar
npm install
npm run dev
# Opens on http://localhost:5173
```

## Key Notes
- **Do NOT open index.html directly** - it imports `.ts` files that require Vite to compile
- **Docker image** is amd64 only. On Apple Silicon, use `--platform linux/amd64`
- Depends on `maplibre-gl-lidar` (npm) for point cloud rendering
- No credentials needed - Planetary Computer and AWS Open Data are both public

## Data Sources
- **COPC**: Microsoft Planetary Computer STAC API (`planetarycomputer.microsoft.com`)
- **EPT**: AWS Open Data via hobuinc/usgs-lidar boundaries TopoJSON

## Bugs Fixed (not yet PR'd to upstream)
- **`_initComponents` never runs**: `isStyleLoaded()` returns false when `addControl()` is called inside `map.on('load', ...)`. Fixed in `UsgsLidarControl.ts:onAdd` by adding `load` and `idle` event fallbacks.
- **localStorage QuotaExceededError**: EPT boundaries TopoJSON too large for localStorage cache. Harmless warning.

## Architecture
- `src/lib/stac/StacSearcher.ts` - Planetary Computer COPC search + SAS token signing
- `src/lib/ept/EptSearcher.ts` - EPT boundaries from GitHub TopoJSON
- `src/lib/core/UsgsLidarControl.ts` - Main MapLibre GL control
- `src/lib/gui/PanelBuilder.ts` - Builds all UI panels (search, results, viz controls)
- `examples/basic/main.ts` - Entry point loaded by `index.html`

---

## TODO: Visualization Enhancements

### 1. Dynamic Elevation Scale / Vertical Exaggeration
- Add a vertical exaggeration multiplier for the point cloud (e.g. 1x, 2x, 5x, 10x)
- Scale should be adjustable as you zoom in/out (like H3 elevation maps)
- Real-world depths and heights (e.g. gorges, valleys) appear too flat at default scale
- This likely requires changes in `maplibre-gl-lidar` or a custom shader/transform
- Consider linking exaggeration to zoom level automatically

### 2. Better Viz Controls - Direct Value Input
- Allow typing exact values for all sliders (point size, opacity, Z offset, elevation range)
- Currently sliders are the only input method - need text input fields alongside them
- Changes in `PanelBuilder.ts` - add number inputs paired with each slider

### 3. Blended Color Modes
- Blend multiple color schemes together (e.g. classification + intensity, elevation + RGB)
- Current implementation only allows one color scheme at a time (`setColorScheme`)
- This requires changes in `maplibre-gl-lidar`'s shader/rendering pipeline
- UI: multi-select or mixing sliders for blending weights between schemes

## TODO: Vector Data Integration (GeoArrow / Overture Maps)

### 4. Load Overture Maps Vector Data via GeoArrow
- Use Kyle Barron's tools: `@geoarrow/geoarrow-js`, `geoarrow-wasm`, `parquet-wasm`
- Or use DuckDB-WASM to query Overture Maps Parquet files directly in the browser
- Relevant repos to investigate:
  - https://github.com/kylebarron/geoarrow-js
  - https://github.com/kylebarron/parquet-wasm
  - https://github.com/duckdb/duckdb-wasm
  - https://github.com/OvertureMaps/overture-maps

### 5. Join Vector Features to Point Cloud
- Spatial join between Overture vector data (buildings, bridges, roads) and LiDAR points
- Goal: show structures like bridges suspended at their actual elevation
- Approach: query Overture for features in the same bbox as loaded LiDAR, then render
  the vector geometry at the Z values from the point cloud
- This could use DuckDB-WASM spatial joins or client-side spatial indexing
- Rendering: extrude vector polygons to point-cloud-derived heights using MapLibre 3D
