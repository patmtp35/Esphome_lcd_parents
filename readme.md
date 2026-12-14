![display](https://github.com/user-attachments/assets/40eef2d1-30c4-4422-82fb-b1c044988802)

# 📟 ESPHome – Afficheur Énergie & Batterie (Shelly / F1ATB / MS-A2) via Home Assistant

Afficheur ESPHome sur écran LCD résistif 2.8" **320 x 240 (CYD, ESP32-2432S028R)** en portrait. Il affiche en temps réel :

- la production solaire
- la consommation EDF / l'injection réseau
- les flux batterie ↔ maison
- l'état et le SOC de la batterie (MS-A2)
- le routeur d'énergie F1ATB (ouverture du triac, durée de routage)
- la météo (Météo-France) et le lever / coucher du soleil
- des graphiques historiques (page 2, ~16 min)

> **Version 5** : toutes les données viennent de **Home Assistant** via l'API ESPHome.
> Plus de MQTT, plus de HTTP vers le Shelly, plus de parsing JSON sur l'ESP.
> L'ancienne version autonome (MQTT + HTTP) est conservée dans [`esphome/legacy/`](esphome/legacy/).

---

## ✨ Fonctionnalités

### 🔋 Batterie
- SOC (moyenne des deux MS-A2) et puissance totale (somme)
- Remplissage graphique aligné avec l'icône batterie
- Indication CHARGE / DÉCHARGE / VEILLE avec flèche batterie ↔ maison
- Bargraph de puissance batterie (±4.4 kW)

### ⚡ Énergie
- Production solaire, consommation EDF, injection réseau (Shelly EM)
- Totaux kWh
- Bargraphs instantanés
- Page 2 : graphe lissé, 190 points (1 point / 5 s), échelle dynamique

### 🔥 Routeur F1ATB
- Ouverture du triac, état ON/OFF, puissance solaire max du jour
- Durée de routage ; énergie routée estimée si la puissance du radiateur est renseignée (`radiateur_w`)

### 🌤️ Météo & soleil
- Température, humidité, température et icône à +3 h (entités Météo-France dans HA)
- Lever / coucher du soleil calculés localement (composant `sun`)

### 🖥️ Interface
- 2 pages, changement de page au toucher, retour auto à la page 1 après 20 s
- Rétroéclairage : éteint la nuit, réduit le soir, réveil tactile 30 s
- Si Home Assistant est perdu, les valeurs passent à `--` (aucune valeur périmée affichée) et l'écran ne redémarre pas (`reboot_timeout: 0s`)

---

## 🧱 Architecture

```
Shelly EM ─┐
F1ATB ─────┼─► Home Assistant ──(API ESPHome)──► ESP32 CYD (affichage lambda C++)
MS-A2 ─────┤
Météo-France┘
```

- **ESPHome** (ESP-IDF), composants `homeassistant` (capteurs), `ili9xxx`, `xpt2046`, `sun`
- Aucun broker MQTT ni script externe nécessaire

## 🔌 Entités Home Assistant utilisées

Toutes se règlent dans le bloc `substitutions` de [`esphome/Lcd_parents.yaml`](esphome/Lcd_parents.yaml) (`ha_*`) : adaptez-les à vos noms d'entités.

| Substitution | Rôle |
|---|---|
| `ha_solar_power` / `ha_solar_total` | Puissance (W) et énergie (kWh) solaire |
| `ha_edf_power` / `ha_edf_total` | Puissance réseau (W, négatif = injection) et énergie (kWh) |
| `ha_f1_open` / `ha_f1_active` / `ha_f1_duree_h` | Ouverture triac (%), état, durée équivalente (**en heures**) |
| `ha_batt_p_a` / `ha_batt_p_b` | Puissance de chaque batterie (W) |
| `ha_batt_soc_a` / `ha_batt_soc_b` | SOC de chaque batterie (%) |
| `ha_meteo_temp` / `ha_meteo_hum` | Température et humidité actuelles |
| `ha_p3h_temp` / `ha_p3h_cond` | Température et condition à +3 h |

Réglages à vérifier :
- `batt_sign` : `"1.0"` = puissance batterie positive en **décharge**. Mettre `"-1.0"` si l'écran affiche CHARGE pendant une décharge.
- `radiateur_w` : puissance du radiateur piloté (W). `"0"` = inconnue, l'énergie routée s'affiche `--`.

## 📦 Fichiers à ajouter (non versionnés)

Le YAML référence des polices et des images qui doivent être placées à côté, dans le dossier ESPHome :

- `fonts/boldfont.ttf`, `fonts/materialdesignicons-webfont.ttf`
- `img/battery_1.png`, `acova.png`, `sunrise.png`, `sunset.png`, `linky.png`, `solaire.png`

## 🔐 Secrets

Copier [`esphome/secrets.yaml.example`](esphome/secrets.yaml.example) en `secrets.yaml` et le renseigner. Ce fichier est ignoré par git (`.gitignore`).

## 📡 Présence Bluetooth (optionnelle)

La version 5.1.0 contient une détection de présence BLE de deux téléphones (iBeacon émis par l'appli Home Assistant Companion, Android) : bloc `esp32_ble_tracker` en bas du fichier et deux `ble_presence`.

- Nécessite l'appli Companion sur les téléphones. **Sans elle, retirer ces blocs** (et les substitutions `ble_*`).
- Le BLE consomme de la RAM sur un CYD (pas de PSRAM) : voir [`docs/notes.md`](docs/notes.md).

## 🗂️ Historique

- **v5.x** : données via Home Assistant (ce fichier)
- **v3.0** : autonome, MQTT (MS-A2, F1ATB, météo) + HTTP Shelly, dans [`esphome/legacy/`](esphome/legacy/)
