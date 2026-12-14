Notes techniques

Les notes ci-dessous concernent surtout la version Home Assistant (`Lcd_parents_HA.yaml`). La version autonome (`Lcd_parents.yaml`) lit ses données en MQTT / HTTP, sans Home Assistant.

## Données / unités
- F1ATB : `Duree_Triac` (et l'entité HA « durée équivalente ») est en **heures** équivalentes pleine puissance. L'ancienne version divisait par 60 en croyant avoir des secondes.
- F1ATB : la voie « T » correspond à la voie solaire du Shelly EM (les totaux concordent). La « puissance max du jour » affichée vient donc de la puissance solaire, remise à zéro à minuit.
- Énergie routée : estimée = heures équivalentes × puissance du radiateur (`radiateur_w`). À remplacer par les entités d'une prise connectée avec mesure quand elle sera installée.
- Batteries : le sens de `bat_power` dépend de l'intégration ; il se règle avec `batt_sign`. À vérifier lors d'une décharge réelle.
- Si une entité batterie est renommée ou supprimée dans HA, l'écran affiche `--` et le point d'état passe au rouge : seules les 4 substitutions `ha_batt_*` sont à corriger.

## API ESPHome
- Les capteurs `platform: homeassistant` reçoivent leur état par poussée ; ils sont `internal: true` pour ne pas être ré-exportés.
- `on_client_disconnected` publie `NaN` sur tous les capteurs : l'écran affiche `--` plutôt qu'une valeur périmée. `unavailable`/`unknown` côté HA donnent aussi `NaN`.
- L'API est utilisée sans clé de chiffrement (réseau local uniquement). Ajouter `encryption: key:` dans `api:` pour la chiffrer.

## Mémoire (CYD sans PSRAM)
- Framebuffer en palette 8 bits ≈ 76,8 Ko.
- Après ajout du BLE : « Heap libre » ≈ 27 Ko, plus gros bloc libre ≈ 21 Ko, stable sur 6 min (capteurs `debug` dans le YAML).
- Si la mémoire devient juste : retirer le BLE, ou essayer `buffer_size: 25%` sur le display (libère ~57 Ko, le lambda s'exécute alors plusieurs fois par rafraîchissement ; non testé).
- Le BLE et le WiFi partagent la radio : `power_save_mode: none`, scan passif à faible cycle.

## Tactile
- `on_touch` se répète tant que le doigt reste posé : le changement de page se fait dans `on_release`, une seule fois par appui.
- Un appui sur un écran éteint ne fait que le réveiller (30 s), sans changer de page.

## Rétroéclairage
- Via les actions `light.turn_on` / `light.turn_off` (un `LightCall` dans un lambda demande un `.perform()`).
- Niveaux : 23 h–6 h éteint, 22 h–7 h réduit, sinon plein ; réveil tactile à 30 % minimum.

## BLE
- Les téléphones changent d'adresse MAC aléatoirement : la détection par MAC n'est pas fiable. La voie viable est l'iBeacon de l'appli Companion (UUID / major / minor).
- Sans l'appli Companion : présence par le WiFi (device_tracker de HA) ou badge BLE à adresse MAC fixe.
