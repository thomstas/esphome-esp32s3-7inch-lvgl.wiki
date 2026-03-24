Markdown
# 🌍 Language & UI Customization

This project features a sophisticated multi-language engine that allows users to switch between languages (e.g., English and Polish) instantly without restarting the ESP32.

## 🛠️ How it works
The system relies on a central translation file: `packages/languages.yaml`. 

1. **Global Variable:** A `current_language` global variable stores the user's choice (0 for English, 1 for Polish, etc.). It uses `restore_value: yes` so the screen remembers your language after a power cut.
2. **Translation Script:** A centralized script called `load_translations` updates every single label on the dashboard using a C++ lambda function.

### Example Logic:
```cpp
// If current_language is 0, use "ENERGY", if 1, use "ZASILANIE"
id(lbl_menu_power).set_text(id(current_language) == 0 ? "ENERGY" : "ZASILANIE");
```
➕ Adding a New Language (e.g., German or Spanish)
Adding a third language is straightforward and doesn't require rebuilding the entire UI.

1. Update the Global Variable
In LCDML.yaml or languages.yaml, ensure the current_language can accept a new value:

0 = English

1 = Polish

2 = Your New Language

2. Update the load_translations Script
Go to packages/languages.yaml and update the lambda for each label. Use a switch statement or nested ternary operators:

```cpp
id(lbl_menu_power).set_text(
  id(current_language) == 0 ? "ENERGY" : 
  (id(current_language) == 1 ? "ZASILANIE" : "ENERGIE")
);
```
3. Add a Toggle Button
On the Settings page, add a button or a select box that increments the current_language variable and then calls:

```YAML
- script.execute: load_translations
```
🎨 UI & Icon Customization
Material Design Icons (MDI)
The dashboard uses the high-quality Material Design Icons font.

Font file: Located in fonts/materialdesignicons-webfont.ttf.

Usage: To use an icon, find its Unicode point on the [MDI Website](https://pictogrammers.com/library/mdi/) and use it in your YAML:

Example: \U000F01B6 for the "Wallet" icon.

UI Synchronization
The project includes a sync_ui_colors script. This ensures that when you switch pages or themes, all elements (borders, icons, texts) maintain a consistent color scheme based on the current system state.

🕰️ Screen Timeout & Brightness
To protect the display from burn-in and save energy:

The screen uses an automated timeout script (screen_timeout_script).

If no touch is detected for a predefined time, the brightness dims to 0%.

Touching the screen instantly triggers the backlight_on script to restore visibility.