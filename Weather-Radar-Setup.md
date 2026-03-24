# 🗺️ Live Weather Radar Setup

This project features a real-time weather radar that displays cloud cover, precipitation, and lightning strikes directly on the 7-inch screen. The images are processed by a script running on your Home Assistant instance.

## ⚙️ How it works
The system uses a Bash script to:
1. Fetch latest weather tiles from **OpenWeatherMap** (Clouds) and **RainViewer** (Rain & Lightning).
2. Use **FFmpeg** to stitch multiple map tiles into a single 800x480 image.
3. Overlay the radar data onto a static base map of your region.
4. Save the final image to the Home Assistant `www` folder for the ESP32 to download.

<img src="https://github.com/thomstas/esphome-esp32s3-7inch-lvgl/blob/main/images/sat_img.jpg?raw=true" width="600">

---

## 🚀 Installation & Requirements

### 1. Prerequisites
You need an API key from OpenWeatherMap (Free tier works perfectly).
Ensure you have `ffmpeg` and `jq` installed on your system. If you use Home Assistant OS, you can run this script via the **Advanced SSH & Web Terminal** add-on or a dedicated automation.

### 2. File Structure
Place the following files in your `/config/www/` directory:
* `mapa_poludnie.png` & `mapa_europa.png` (Static base maps).
* `font.ttf` (Used by FFmpeg to draw the timestamp on the image).
* `pusta_warstwa.png` (A transparent placeholder for error handling).

---

## 🛠️ Customizing for Your Region

The default script is configured for **Southern Poland and Central Europe**. If you live elsewhere, you must modify the **Tile Coordinates (X, Y)** and the **Zoom Level**.

### Finding your Tiles:
1. Go to [OpenStreetMap Tile Debugger](https://tools.geofabrik.de/mc/).
2. Set the Zoom level (e.g., `7` for local, `4` for continent).
3. Find the X and Y coordinates of your city.
4. Update the `for` loops in the script:

```bash
# Example for Poland (Zoom 7)
for X in 70 71 72; do
    for Y in 42 43; do
        # Coordinates go here
    done
done