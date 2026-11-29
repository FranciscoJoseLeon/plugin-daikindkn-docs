# Daikin DKN Cloud (`daikindkn`)

Plugin para controlar equipos de aire acondicionado Daikin equipados con el controlador Wi-Fi **ES.DKNWSERVER** a través de la nube DKN (`dkn.airzonecloud.com`).

## Instalación y configuración
1. Copia la carpeta `daikindkn` en `/var/www/html/plugins/` de tu servidor Jeedom (o instálalo como archivo ZIP desde el gestor de plugins si está habilitado).
2. Activa el plugin desde **Plugins → Gestión de plugins**.
3. Introduce tu **Email** y **Contraseña** de DKN Cloud (`dkn.airzonecloud.com`) y guarda la configuración.
4. Pulsa **Sincronizar unidades** para descubrir automáticamente tus instalaciones y equipos Daikin.

## Comandos disponibles
* **Información:** Estado (`power`), Modo (`mode_name` / `mode_raw`), Temperatura Ambiente (`local_temp`), Consigna (`target_temp`, `cold_consign`, `heat_consign`), Velocidad del ventilador (`fan_speed`), Escenario (`scenary`), Conectado (`online`) y Errores (`machine_errors`).
* **Acciones:** Encender (`on`), Apagar (`off`), Fijar Consigna (`set_target_temp`), Cambiar Modo (`set_mode`: Frío, Calor, Ventilación, Auto, Seco/Deshumidificación), Fijar Velocidad (`set_fan_speed`), Cambiar Escenario (`set_scenary`) y Actualizar (`refresh`).

## Compatibilidad con Alexa y Google Home / Gemini (`gsh`)
Los comandos ya incluyen los tipos genéricos estándar de Jeedom (`THERMOSTAT_*`, `ENERGY_*`). Para usarlo por voz:
1. Instala el plugin oficial **`Google Smarthome` (`gsh`)** (compatible con Google Assistant y Gemini en Google Home) y/o **`Alexa` (`alexa`)**.
2. Activa tu equipo `daikindkn` como **Termostato / Climatización** y mapea los modos (`Frío` → `cool`, `Calor` → `heat`, `Auto` → `auto`, `Ventilación` → `fan-only`, `Seco` → `dry`, `Apagado` → `off`).
3. Sincroniza tus dispositivos en Google Home o Alexa.
