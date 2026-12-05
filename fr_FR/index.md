# Daikin DKN Cloud (`daikindkn`)

Plugin Jeedom permettant de contrôler et superviser les climatiseurs Daikin équipés de la passerelle Wi-Fi **ES.DKNWSERVER** via le cloud DKN (`dkn.airzonecloud.com`).

## Installation et configuration
1. Installez et activez le plugin depuis **Plugins → Gestion des plugins**.
2. Renseignez votre **Email** et votre **Mot de passe** DKN Cloud (`dkn.airzonecloud.com`), choisissez la langue du widget si besoin, puis **cliquez impérativement sur Sauvegarder** (en haut à droite).
3. Une fois la configuration enregistrée, cliquez sur **Synchroniser les unités** pour découvrir automatiquement vos installations et unités Daikin.

## Design du widget
Dans l'onglet **Équipement**, choisissez le style visuel du widget :
* **Daikin BRC1E53** (écran LCD bleu + navigation centrale)
* **Daikin BRC1D52** (classique LCD gris)
* **Daikin Madoka BRC1HHDW** (cercle noir)
* **Compact Moderne** (accès direct en 1 clic)

## Commandes disponibles
* **Informations :** Connecté (`online`), État (`power`), Température ambiante (`local_temp`), Consigne (`target_temp`, `cold_consign`, `heat_consign`), Vitesse de ventilation (`fan_speed`), Mode (`mode_name` / `mode_raw`), Mode Alexa/ASH (`alexa_mode`), Scénario (`scenary`), Erreurs (`machine_errors`), Minuteur Nuit (`sleep_time`), Min./Max. Absent (`min_temp_unoccupied`, `max_temp_unoccupied`), Programmation DKN (`progs_enabled`) et Dernière connexion (`connection_date`).
* **Actions :** Rafraîchir (`refresh`), Allumer (`on`), Éteindre (`off`), Régler consigne (`set_target_temp`), Changer mode (`set_mode` : Éteint, Froid, Chaud, Ventilation, Auto, Sec), Boutons directs de mode (`mode_heat`, `mode_cool`, `mode_auto`, `mode_off`), Régler vitesse (`set_fan_speed`), Changer scénario (`set_scenary`), Régler minuteur nuit (`set_sleep_time`), Régler limites absent (`set_min_temp_unoccupied`, `set_max_temp_unoccupied`) et Activer/Désactiver programmation (`progs_on`, `progs_off`).

## Association rapide avec Alexa (`ash`) et Google Home / Gemini (`gsh`)
Le plugin configure **automatiquement** tous les types génériques requis lors de la synchronisation (`THERMOSTAT_TEMPERATURE`, `THERMOSTAT_SETPOINT`, `THERMOSTAT_SET_SETPOINT`, `THERMOSTAT_STATE`, `THERMOSTAT_MODE` au format standard `OFF/HEAT/COOL/AUTO`, `THERMOSTAT_SET_MODE`, `ENERGY_ON` et `ENERGY_OFF`). **Aucune configuration manuelle des types génériques n'est nécessaire.**

### Alexa (plugin officiel `ash`)
1. Allez dans **Plugins → Communication → Alexa (`ash`)**.
2. Sur la ligne de votre climatiseur Daikin :
   * Cochez **Transmettre**.
   * Dans **Type**, sélectionnez **`Climatisation`** (recommandé) ou `Thermostat`.
   * Dans **Pseudo**, indiquez le nom vocal souhaité (ex. `Climatisation Salon`).
3. Cliquez sur **Sauvegarder** en haut à droite dans **ASH**.
4. Dites à votre enceinte : ***"Alexa, découvre mes appareils"***.
5. Vous pouvez maintenant le piloter depuis l'application Alexa ou à la voix (*"Alexa, mets Climatisation Salon à 22 degrés"*, *"Alexa, mets Climatisation Salon en mode froid / chaud / auto / éteint"*).

### Google Assistant / Google Home / Gemini (plugin officiel `gsh`)
*(Remarque : ces étapes sont fournies à titre indicatif et peuvent varier selon la version du plugin `gsh` ou de Google Home).*
1. Allez dans **Plugins → Communication → Google Smarthome (`gsh`)**.
2. Cochez **Transmettre**, sélectionnez **Type = `Thermostat`** et cliquez sur **Sauvegarder**.
3. Dites : ***"Ok Google, synchronise mes appareils"***.
