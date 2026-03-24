Markdown
# 🏠 Home Assistant Integration

For the dashboard to display live data and control your home, you must establish a two-way communication between ESPHome and Home Assistant.

## 1. Enabling the Native API
The dashboard communicates via the ESPHome Native API, which is much faster and more reliable than MQTT. Ensure your main `LCDML.yaml` includes:

```yaml
api:
  password: "your_password" # Optional but recommended
After flashing, Home Assistant should automatically discover the new device. Go to Settings > Devices & Services to add it.

2. Setting up Sensors (sensors.yaml)
Your UI pulls data from Home Assistant entities. You need to map your local HA entities to the ESPHome internal IDs.

In your packages/sensors.yaml, you should define them like this:

YAML
sensor:
  - platform: homeassistant
    id: house_power_consumption
    entity_id: sensor.actual_power_usage # Change to your HA entity ID
    internal: true
Critical Entities to Map:
Energy: sensor.power_production, sensor.grid_export, sensor.house_consumption.

Climate: climate.living_room_thermostat (for target and current temp).

Utilities: sensor.monthly_water_cost, sensor.monthly_gas_cost.


3. Running the Weather Radar Script
To see the live maps on the screen, Home Assistant needs to execute the radar_sync.sh script periodically.

Step A: Define Shell Command
Add this to your Home Assistant configuration.yaml:

YAML
shell_command:
  update_weather_radar: "bash /config/scripts/radar_sync.sh"
Step B: Create an Automation
Create an automation to refresh the maps every 10 minutes:

YAML
automation:
  - alias: "System: Update Weather Radar Maps"
    trigger:
      - platform: time_pattern
        minutes: "/10"
    action:
      - service: shell_command.update_weather_radar
4. Troubleshooting Entities
If you see "0" or "NaN" on the screen:

Check Entity IDs: Ensure the entity_id in your YAML exactly matches the one in Home Assistant.

State Availability: Ensure the sensor is not "Unavailable" or "Unknown" in HA.

API Status: Verify the logs in ESPHome dashboard to ensure the device is connected to the HA API.

5. Camera / Image Proxy (Optional)
The dashboard downloads images from the /local/ (www) folder. If you have security restrictions, ensure that the www folder is accessible to the ESP32's IP address without requiring a login, or use the Home Assistant camera proxy.