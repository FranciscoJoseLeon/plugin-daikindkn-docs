# Daikin DKN Cloud (`daikindkn`)

Plugin Jeedom permettant de contrôler et superviser les climatiseurs Daikin équipés de la passerelle Wi-Fi **ES.DKNWSERVER** via le cloud DKN (`dkn.airzonecloud.com`).

## Installation et configuration
1. Installez et activez le plugin depuis **Plugins → Gestion des plugins**.
2. Renseignez votre **Email** et votre **Mot de passe** DKN Cloud (`dkn.airzonecloud.com`), puis sauvegardez.
3. Cliquez sur **Synchroniser les unités** pour découvrir automatiquement vos installations et unités Daikin.

## Commandes disponibles
* **Informations :** État (`power`), Mode (`mode_name` / `mode_raw`), Température ambiante (`local_temp`), Consigne (`target_temp`, `cold_consign`, `heat_consign`), Vitesse de ventilation (`fan_speed`), Scénario (`scenary`), En ligne (`online`) et Erreurs (`machine_errors`).
* **Actions :** Allumer (`on`), Éteindre (`off`), Régler consigne (`set_target_temp`), Changer mode (`set_mode` : Froid, Chaud, Ventilation, Auto, Sec/Déshumidification), Régler vitesse (`set_fan_speed`), Changer scénario (`set_scenary`) et Rafraîchir (`refresh`).

## Design du widget
Dans l'onglet **Équipement**, choisissez le style visuel du widget :
* **Daikin BRC1E53** (écran LCD bleu + navigation centrale)
* **Daikin BRC1D52** (classique LCD gris)
* **Daikin Madoka BRC1HHDW** (cercle noir)
* **Compact Moderne** (accès direct en 1 clic)

## Compatibilité Alexa et Google Home / Gemini (`gsh`)
Les commandes utilisent les types génériques Jeedom (`THERMOSTAT_*`, `ENERGY_*`). Associez votre équipement dans les plugins officiels **`Google Smarthome` (`gsh`)** ou **`Alexa` (`alexa`)** en tant que **Thermostat / Climatisation**.
