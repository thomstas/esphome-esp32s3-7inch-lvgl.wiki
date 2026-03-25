# 🔋 Battery & INA219 Setup

To ensure the dashboard survives power outages, you can install a 1S Li-Ion/Li-Po battery as a UPS. We use an **INA219 module** for precise monitoring.

<img src="https://github.com/thomstas/esphome-esp32s3-7inch-lvgl/blob/main/images/battery.jpg?raw=true" width="600">

## 1. Wiring the INA219
Connect the INA219 module via I2C to the ESP32-S3:
* **VCC:** 3.3V
* **GND:** Common Ground
* **SDA / SCL:** Connect to the I2C pins defined in `i2c.yaml` (e.g., GPIO 17 & 18).
* **Vin+ / Vin-:** Connect in series between your 1S Battery positive terminal and the board's battery input.

## 2. Software Calibration
In the `packages/battery.yaml` file, the voltage is translated into a UI percentage using linear calibration:
* `4.2V` -> 100% (Fully charged)
* `3.2V` -> 0% (Discharged)

A `clamp` filter is applied in the code to ensure the UI never displays values above 100% or below 0%.



