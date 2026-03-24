🖼️ Creating Custom Base Maps
The weather radar script overlays real-time data onto a static background image. For the radar to be accurate, your base map must perfectly match the geographic coordinates of the downloaded tiles.

1. Map Specifications
Resolution: 800x480 pixels (Native screen resolution).

Format: PNG (Non-transparent is fine for the base layer).

Content: Should include coastlines, borders, and major cities for reference.

2. How to Generate the Perfect Base Map
The easiest way to get a matching map is to use a Map Tile Downloader or a simple OpenStreetMap export.

Method: OpenStreetMap (OSM) Static Map
Identify your Coordinates: Use the same X, Y and Zoom levels as in your radar_sync.sh script.

Stitch the Background: Just like the script stitches clouds, you need to stitch the "base" tiles.

For Poland (Zoom 7): If your script downloads tiles X: 70-72 and Y: 42-43, you need to download the standard OSM map tiles for these exact coordinates.

Stitch them together: Use an image editor (GIMP/Photoshop) or ffmpeg to combine them into one 768x512 block (3x2 tiles of 256px), and then crop/scale it to 800x480 to match the screen.

3. Recommended Tools
[Static Map Maker](https://staticmapmaker.com/): A great web tool where you can enter your center coordinates and size (800x480) to get a clean PNG.

[Snazzy Maps](https://snazzymaps.com/): If you want a "Dark Mode" or "High Contrast" map that looks great on an LCD screen, use this to style your Google Maps/OSM view before exporting.

4. Why 800x480?
The script uses scale=800:480 in FFmpeg. If your base map has different proportions than the stitched tiles, the rain will appear shifted (e.g., it will look like it's raining in Berlin when it's actually raining in Poznań).

Pro Tip for Alignment:
Run the script once without a base map.

Look at the tmp_r_pl.png (rain layer).

Open your base map in an editor and overlay the rain layer.

If the cities don't align with the rain, nudge your base map until they do, then save it as your new mapa_poludnie.png.