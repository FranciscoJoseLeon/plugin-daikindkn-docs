# Daikin DKN Cloud (`daikindkn`)

Plugin para controlar equipos de aire acondicionado Daikin equipados con el controlador Wi-Fi **ES.DKNWSERVER** a través de la nube DKN (`dkn.airzonecloud.com`).

## Instalación y configuración
1. Instala y activa el plugin desde **Plugins → Gestión de plugins**.
2. Introduce tu **Email** y **Contraseña** de DKN Cloud (`dkn.airzonecloud.com`), elige el idioma del widget si lo deseas y **pulsa Guardar** (arriba a la derecha).
3. Una vez guardada la configuración, pulsa **Sincronizar unidades** para descubrir automáticamente tus instalaciones y equipos Daikin.

## Diseño del widget
En la pestaña **Equipo** de cada unidad puedes elegir el aspecto del mando:
* **Daikin BRC1E53** (LCD azul retroiluminado + ruleta central y menú interno)
* **Daikin BRC1D52** (clásico LCD gris)
* **Daikin Madoka BRC1HHDW** (esfera circular negra)
* **Compacto Moderno** (acceso directo en 1 clic)

## Comandos disponibles
* **Información:** Conectado (`online`), Estado (`power`), Temperatura Ambiente (`local_temp`), Consigna (`target_temp`, `cold_consign`, `heat_consign`), Velocidad del ventilador (`fan_speed`), Modo (`mode_name` / `mode_raw`), Modo Alexa/ASH (`alexa_mode`), Escenario (`scenary`), Errores (`machine_errors`), Tiempo Noche (`sleep_time`), Mín./Máx. Ausente (`min_temp_unoccupied`, `max_temp_unoccupied`), Programación DKN (`progs_enabled`) y Última Conexión (`connection_date`).
* **Acciones:** Actualizar (`refresh`), Encender (`on`), Apagar (`off`), Fijar Consigna (`set_target_temp`), Cambiar Modo (`set_mode`: Apagado, Frío, Calor, Ventilación, Auto, Seco), Botones directos de modo (`mode_heat`, `mode_cool`, `mode_auto`, `mode_off`), Fijar Velocidad (`set_fan_speed`), Cambiar Escenario (`set_scenary`), Fijar Tiempo Noche (`set_sleep_time`), Fijar Límites Ausente (`set_min_temp_unoccupied`, `set_max_temp_unoccupied`) y Activar/Desactivar Programación (`progs_on`, `progs_off`).

## Emparejamiento rápido con Alexa (`ash`) y Google Home / Gemini (`gsh`)
El plugin configura **automáticamente** todos los tipos genéricos necesarios al sincronizar (`THERMOSTAT_TEMPERATURE`, `THERMOSTAT_SETPOINT`, `THERMOSTAT_SET_SETPOINT`, `THERMOSTAT_STATE`, `THERMOSTAT_MODE` en formato `OFF/HEAT/COOL/AUTO`, `THERMOSTAT_SET_MODE`, `ENERGY_ON` y `ENERGY_OFF`). **No tienes que modificar ningún tipo genérico manualmente.**

### Alexa (plugin oficial `ash`)
1. Ve a **Plugins → Comunicación → Alexa (`ash`)**.
2. En la fila de tu equipo Daikin:
   * Marca **Transmitir** (`Transmettre`).
   * En **Tipo** (`Type`), selecciona **`Climatización`** (`Climatisation`, recomendado) o `Thermostat`.
   * En **Alias** (`Pseudo`), pon el nombre con el que quieras llamarlo por voz (por ejemplo, `Aire Acondicionado` o `Clima Salón`).
3. Pulsa **Guardar** (`Sauvegarder`) arriba a la derecha en **ASH**.
4. Di a tu altavoz: ***"Alexa, descubre mis dispositivos"***.
5. Ya puedes controlarlo desde la app de Alexa o por voz (*"Alexa, pon Aire Acondicionado a 22 grados"*, *"Alexa, pon Aire Acondicionado en modo frío / calor / automático / apagado"*).

### Google Assistant / Google Home / Gemini (plugin oficial `gsh`)
*(Nota: estos pasos son orientativos y pueden variar según la versión del plugin `gsh` o de Google Home).*
1. Ve a **Plugins → Comunicación → Google Smarthome (`gsh`)**.
2. Marca **Transmitir**, selecciona **Tipo = `Thermostat`** y pulsa **Guardar**.
3. Di: ***"Ok Google, sincroniza mis dispositivos"***.
