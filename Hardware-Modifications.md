🛠️ Hardware Modifications & Setup (Updated)
This page provides technical instructions for hardware enhancements using non-invasive methods whenever possible.

1. Backlight PWM Modification (The "Pro" Way)
Unlike older methods that require cutting traces, this modification uses the dedicated solder pads available on the PCB and the existing internal wiring.

Instructions:
Identify the Solder Pad: Locate the dedicated PWM solder pad for the backlight driver on the main board.

<img src="https://github.com/thomstas/esphome-esp32s3-7inch-lvgl/blob/main/images/backlight_mod.jpg?raw=true" width="600">

Utilize RS485 Connector Wiring: To keep the build clean, use the blacj wire from the plug connected to the RS485 port.

Solder the Connection: Connect this red wire directly to the backlight PWM solder pad.

Link to ESP32: Ensure the other end of this circuit is linked to an available ESP32-S3 GPIO (as defined in your LCDML.yaml).

Advantages:
Non-invasive: No need to cut any PCB traces.

Reversible: You can easily desolder the wire if you want to return to factory settings.

Clean Cable Management: Using the existing RS485 plug keeps the internal wiring organized.

2. Battery Monitoring with INA219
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