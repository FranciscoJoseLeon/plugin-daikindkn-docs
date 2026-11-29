# Daikin DKN Cloud (`daikindkn`)

Jeedom plugin to control and monitor Daikin air conditioning units equipped with the **ES.DKNWSERVER** Wi-Fi gateway via DKN Cloud (`dkn.airzonecloud.com`).

## Installation & Configuration
1. Install and enable the plugin from **Plugins → Plugin Management**.
2. Enter your DKN Cloud **Email** and **Password** (`dkn.airzonecloud.com`) and save.
3. Click **Sync devices** to automatically discover your Daikin installations and units.

## Available Commands
* **Info:** State (`power`), Mode (`mode_name` / `mode_raw`), Room Temperature (`local_temp`), Setpoint (`target_temp`, `cold_consign`, `heat_consign`), Fan Speed (`fan_speed`), Preset (`scenary`), Online (`online`), and Errors (`machine_errors`).
* **Actions:** Turn On (`on`), Turn Off (`off`), Set Temperature (`set_target_temp`), Set Mode (`set_mode`: Cool, Heat, Fan, Auto, Dry), Set Fan Speed (`set_fan_speed`), Set Preset (`set_scenary`), and Refresh (`refresh`).

## Widget Design
In the **Device** tab, choose the controller visual style:
* **Daikin BRC1E53** (blue LCD + center navigation)
* **Daikin BRC1D52** (classic grey LCD)
* **Daikin Madoka BRC1HHDW** (black circular display)
* **Modern Compact** (1-click direct access)

## Alexa & Google Home / Gemini (`gsh`) Compatibility
Commands include standard Jeedom generic types (`THERMOSTAT_*`, `ENERGY_*`). Link your device in the official **`Google Smarthome` (`gsh`)** or **`Alexa` (`alexa`)** plugins as a **Thermostat / HVAC** device.
