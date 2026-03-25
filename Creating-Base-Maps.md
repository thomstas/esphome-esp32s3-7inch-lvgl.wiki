### 8. Strona: `Creating Base Maps`

# 🖼️ Creating Base Maps

For the radar to align perfectly, you need a static background map (800x480) that matches your script's tile coordinates.

## How to match coordinates
If your script downloads tiles `X: 70-72` and `Y: 42-43` (Zoom 7), your base map must cover that exact geographic bounding box.

## Generating the image
1. Use an OpenStreetMap exporter or a tool like [Static Map Maker](https://staticmapmaker.com/).
2. Set the resolution strictly to **800x480 pixels** (PNG format).
3. Save the images as `mapa_poludnie.png` (Local) and `mapa_europa.png` (Continent) inside your HA `/config/www/` folder.

*Tip: Use a dark-themed map style so it doesn't blind you at night and provides good contrast for rain and lightning overlays.*