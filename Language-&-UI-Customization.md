---

### 5. `Language & UI Customization`

# 🌍 Language & UI Customization

The dashboard features a seamless multi-language engine.

## How it Works
Languages are switched instantly via the `languages.yaml` package without rebooting.
* The system uses a global variable `current_language` (0 = English, 1 = Polish).
* A script called `load_translations` updates all labels using C++ lambdas.

### Adding a New Language
To add a third language (e.g., German):
1. Expand the lambda logic in `languages.yaml`:
```cpp
id(lbl_menu_power).set_text(
  id(current_language) == 0 ? "ENERGY" : 
  (id(current_language) == 1 ? "ZASILANIE" : "ENERGIE")
);
```
2. Add a UI button to set current_language to 2 and execute the load_translations script.

Fonts & Icons
We use the Material Design Icons (MDI) font (materialdesignicons-webfont.ttf). To change an icon, replace its Unicode value in the YAML file (e.g., \U000F01B6).