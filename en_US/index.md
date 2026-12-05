# Daikin DKN Cloud (`daikindkn`)

Jeedom plugin to control and monitor Daikin air conditioning units equipped with the **ES.DKNWSERVER** Wi-Fi gateway via DKN Cloud (`dkn.airzonecloud.com`).

## Installation & Configuration
1. Install and enable the plugin from **Plugins → Plugin Management**.
2. Enter your DKN Cloud **Email** and **Password** (`dkn.airzonecloud.com`), choose your preferred widget language if needed, and **click Save** (top right).
3. Once saved, click **Sync devices** to automatically discover your Daikin installations and units.

## Widget Design
In the **Device** tab, choose the controller visual style:
* **Daikin BRC1E53** (blue LCD + center navigation)
* **Daikin BRC1D52** (classic grey LCD)
* **Daikin Madoka BRC1HHDW** (black circular display)
* **Modern Compact** (1-click direct access)

## Available Commands
* **Info:** Online (`online`), State (`power`), Room Temperature (`local_temp`), Setpoint (`target_temp`, `cold_consign`, `heat_consign`), Fan Speed (`fan_speed`), Mode (`mode_name` / `mode_raw`), Alexa/ASH Mode (`alexa_mode`), Preset (`scenary`), Errors (`machine_errors`), Sleep Timer (`sleep_time`), Unoccupied Min/Max (`min_temp_unoccupied`, `max_temp_unoccupied`), DKN Schedule (`progs_enabled`), and Last Connection (`connection_date`).
* **Actions:** Refresh (`refresh`), Turn On (`on`), Turn Off (`off`), Set Temperature (`set_target_temp`), Set Mode (`set_mode`: Off, Cool, Heat, Fan, Auto, Dry), Direct mode buttons (`mode_heat`, `mode_cool`, `mode_auto`, `mode_off`), Set Fan Speed (`set_fan_speed`), Set Preset (`set_scenary`), Set Sleep Timer (`set_sleep_time`), Set Unoccupied Limits (`set_min_temp_unoccupied`, `set_max_temp_unoccupied`), and Enable/Disable Schedule (`progs_on`, `progs_off`).

## Quick Pairing with Alexa (`ash`) & Google Home / Gemini (`gsh`)
The plugin **automatically** sets all required Jeedom generic types during sync (`THERMOSTAT_TEMPERATURE`, `THERMOSTAT_SETPOINT`, `THERMOSTAT_SET_SETPOINT`, `THERMOSTAT_STATE`, `THERMOSTAT_MODE` outputting `OFF/HEAT/COOL/AUTO`, `THERMOSTAT_SET_MODE`, `ENERGY_ON`, and `ENERGY_OFF`). **No manual generic type editing is required.**

### Alexa (official `ash` plugin)
1. Go to **Plugins → Communication → Alexa (`ash`)**.
2. On your Daikin unit row:
   * Check **Transmit**.
   * Set **Type** to **`Air Conditioner`** (`Climatisation`, recommended) or `Thermostat`.
   * Set **Nickname** (`Pseudo`) to the voice name you want (e.g. `Living Room AC`).
3. Click **Save** at the top right in **ASH**.
4. Say: ***"Alexa, discover my devices"***.
5. You can now control it from the Alexa app or by voice (*"Alexa, set Living Room AC to 22 degrees"*, *"Alexa, set Living Room AC to cool / heat / auto / off"*).

### Google Assistant / Google Home / Gemini (official `gsh` plugin)
*(Note: these steps are indicative and may vary depending on the `gsh` plugin version or Google Home updates).*
1. Go to **Plugins → Communication → Google Smarthome (`gsh`)**.
2. Check **Transmit**, set **Type = `Thermostat`**, and click **Save**.
3. Say: ***"Ok Google, sync my devices"***.
