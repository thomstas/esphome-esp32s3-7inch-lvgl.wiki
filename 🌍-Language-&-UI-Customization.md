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