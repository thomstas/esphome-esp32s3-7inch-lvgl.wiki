# 🏠 Home Assistant Integration

This dashboard relies on the native ESPHome API to communicate with Home Assistant.

## 1. Initial Connection
Make sure your `LCDML.yaml` includes the API block:
```yaml
api:
  password: "your_api_password" # Optional
```
Once flashed, Home Assistant will auto-discover the device. Go to **Settings > Devices & Services** to configure it.

## 2. Mapping Sensors
The UI expects specific internal IDs. You must edit packages/sensors.yaml to link your home's entities:
```YAML
sensor:
  - platform: homeassistant
    id: house_power_consumption
    entity_id: sensor.your_home_power_watts
    internal: true
```
Note: Make sure your HA entities are available and outputting correct units (e.g., Watts for power, °C for temperature).