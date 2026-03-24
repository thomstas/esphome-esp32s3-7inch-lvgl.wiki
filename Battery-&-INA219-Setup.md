2. Battery Monitoring with INA219

<img src="https://github.com/thomstas/esphome-esp32s3-7inch-lvgl/blob/main/images/battery.jpg?raw=true" width="600">

To turn this dashboard into a reliable UPS-backed device, we use a 1S Li-Po/Li-Ion battery combined with an INA219 monitoring module.

Connection Diagram:
VCC: Connect to 3.3V or 5V (depending on your module version).

GND: Common ground.

SCL/SDA: Connect to the ESP32-S3 I2C pins (standard: GPIO 18/17 or as defined in i2c.yaml).

Vin+ / Vin-: Insert the INA219 in series between the battery positive terminal and the board's battery input.

Why use INA219?
While the ESP32 can measure voltage via ADC, the INA219 provides:

High Precision: Much more accurate voltage readings.

Current Monitoring: Shows if the battery is currently charging or discharging.

Bus Voltage Stability: Independent of CPU noise.

3. Battery Calibration (1S Li-Ion)
The software in this repository (see packages/battery.yaml) uses a linear calibration to translate voltage into a human-readable percentage:

4.2V = 100% (Fully Charged)

3.2V = 0% (Discharge Cut-off)

The code includes a clamp filter to ensure the UI never displays values outside the 0-100% range, even during slight voltage fluctuations.