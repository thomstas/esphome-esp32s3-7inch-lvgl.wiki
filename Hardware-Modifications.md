# 🛠️ Hardware Modifications

To unlock the full potential of the 7-inch display, including software brightness control (PWM), we use a non-invasive hardware modification.

## Backlight PWM Modification (The "Pro" Way)
Unlike methods that require cutting PCB traces, this approach uses dedicated solder pads and existing wiring.

<img src="https://github.com/thomstas/esphome-esp32s3-7inch-lvgl/blob/main/images/backlight_mod.jpg?raw=true" width="600">

### Instructions:
1. **Identify the Solder Pad:** Locate the dedicated PWM solder pad for the backlight driver on the main board.
2. **Utilize RS485 Wiring:** To keep the build clean, use the **red wire** from the plug connected to the **RS485 port** (if unused).
3. **Solder the Connection:** Connect this red wire directly to the backlight PWM solder pad. 
4. **Link to ESP32:** Ensure the other end of this circuit is routed to an available ESP32-S3 GPIO pin defined in your `LCDML.yaml` (under the `ledc` output).

*Benefits: No permanent damage to the PCB, clean cable management, and easily reversible.*



