🛠️ Hardware Modifications & Setup (Updated)
This page provides technical instructions for hardware enhancements using non-invasive methods whenever possible.

Backlight PWM Modification (The "Pro" Way)
Unlike older methods that require cutting traces, this modification uses the dedicated solder pads available on the PCB and the existing internal wiring.

<img src="https://github.com/thomstas/esphome-esp32s3-7inch-lvgl/blob/main/images/backlight_mod.jpg?raw=true" width="600">

Instructions:
* **Identify the Solder Pad:** Locate the dedicated PWM solder pad for the backlight driver on the main board.
*  **Utilize RS485 Connector Wiring:** To keep the build clean, use the black wire from the plug connected to the RS485 port.
* **Solder the Connection:** Connect this red wire directly to the backlight PWM solder pad.
* **Link to ESP32:** Ensure the other end of this circuit is linked to an available ESP32-S3 GPIO (as defined in your LCDML.yaml).