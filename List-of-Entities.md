# 📋 Required Home Assistant Entities

Map these in your `sensors.yaml` to fully populate the dashboard:

### ☀️ Weather & Environment
* **Outdoor/Indoor Humidity** (`%`) & **Pressure** (`hPa`)
* **Wind Speed** (`km/h`) & **Wind Direction** (`°`)
* **Solar Radiation** (`W/m²`) & **UV Index**
* **Precipitation** (`mm/h`, `mm`)

### ⚡ Photovoltaics & Power
* **Current Power** (`W`) & **PV Yield Today/Total** (`kWh`)
* **Inverter AC Grid** (`V`, `A`, `Hz`) & **DC Panels** (`V`, `A`)

### 💰 Costs & Utilities
* **Electricity, Water, and Gas Costs** (`currency`)
* **PV Profit & Savings** (`currency`)

### 🌡️ Climate Control
* **Room Temperature** (`°C`) & **Target Setpoint** (`°C`)
* **Heating State** (`boolean`)