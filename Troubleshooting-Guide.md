---

### 6`Troubleshooting Guide`

# 🔧 Troubleshooting Guide

### 1. Values show as "0" or "NaN"
* **Cause:** ESPHome cannot fetch the data from Home Assistant.
* **Fix:** Double-check the `entity_id` in `sensors.yaml`. Verify that the sensor is not marked as "Unavailable" in Home Assistant.

### 2. Screen is completely black
* **Cause:** Backlight PWM is set to 0%, or the hardware modification failed.
* **Fix:** Touch the screen to trigger the `backlight_on` script. If that fails, verify your RS485 red wire soldering and ensure the correct GPIO is assigned to the `ledc` platform.

### 3. Weather Radar is not updating
* **Cause:** The Bash script is not running, or API limits reached.
* **Fix:** Ensure the automation in Home Assistant is firing every 10 minutes. Check the Home Assistant logs for `shell_command` errors.

### 4. Boot Loop or Crash
* **Cause:** Out of memory (RAM/PSRAM issue) or missing font files.
* **Fix:** Ensure `board_has_psram` is enabled in your compile flags and that `font.ttf` files exist in the exact paths specified.