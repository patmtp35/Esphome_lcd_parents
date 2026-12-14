![display](https://github.com/user-attachments/assets/40eef2d1-30c4-4422-82fb-b1c044988802)

# 📟 ESPHome – Afficheur Énergie & Batterie (Shelly / F1ATB / MS-A2)

> 🆕 **Nouvelle version disponible (v5.1.0) : [`Lcd_parents_HA.yaml`](esphome/Lcd_parents_HA.yaml)**, qui lit ses données depuis **Home Assistant**.
> La version autonome (sans Home Assistant), [`Lcd_parents.yaml`](esphome/Lcd_parents.yaml), reste disponible et maintenue. [Comparer les deux versions ↓](#-deux-versions-deux-façons-dalimenter-lécran)

Afficheur ESPHome sur écran LCD résistif 2.8" **320 x 240 (CYD, ESP32-2432S028R)** en portrait. Il affiche en temps réel la production solaire, la consommation EDF, les flux batterie ↔ maison, le SOC de la batterie (MS-A2), le routeur d'énergie F1ATB, la météo, et des graphiques historiques en page 2.

## 🔀 Deux versions, deux façons d'alimenter l'écran

| | **Autonome** | **Home Assistant** |
|---|---|---|
| Fichier | [`esphome/Lcd_parents.yaml`](esphome/Lcd_parents.yaml) | [`esphome/Lcd_parents_HA.yaml`](esphome/Lcd_parents_HA.yaml) |
| Version | 3.0 | 5.1.0 |
| Home Assistant | **Non requis** | **Requis** |
| Source des données | MQTT (MS-A2, F1ATB, météo) + HTTP (Shelly EM) | Entités HA via l'API ESPHome |
| Prérequis | Broker MQTT + script météo | Instance HA avec les entités ci-dessous |

Les deux versions sont maintenues : la version autonome reste utilisable sur une installation sans domotique.

---

## 🅰️ Version autonome (sans Home Assistant)

### ✨ Fonctionnalités

**🔋 Batterie** : SOC total (maître + esclave), remplissage graphique aligné avec l'icône batterie, indication CHARGE / DÉCHARGE / VEILLE, flèche batterie ↔ maison, bargraph de puissance (±4.4 kW).

**⚡ Énergie** : production solaire, consommation EDF, injection réseau, bargraphs instantanés, graphe historique lissé (120 points).

**🌤️ Météo** : température, humidité, prévision à +3 h, icônes météo MDI, parsing JSON MQTT optimisé (faible charge CPU).

**🖥️ Interface** : multi-pages, couleurs dynamiques selon les états, polices personnalisées + Material Design Icons.

### 🧱 Architecture
- **ESPHome**
- **MQTT** : MS-A2 (maître + esclave), routeur énergie F1ATB, météo
- **HTTP** : Shelly
- **Display lambda C++** pour le rendu graphique

---

## 🅱️ Version Home Assistant

Toutes les données viennent de **Home Assistant** via l'API ESPHome : plus de MQTT, plus de HTTP vers le Shelly, plus de parsing JSON sur l'ESP.

### ✨ Fonctionnalités

- 🔋 **Batterie** : SOC (moyenne des deux MS-A2), puissance totale (somme), CHARGE / DÉCHARGE / VEILLE, bargraph ±4.4 kW
- ⚡ **Énergie** : solaire, EDF, injection (Shelly EM), totaux kWh, page 2 avec graphe lissé de 190 points (1 point / 5 s)
- 🔥 **F1ATB** : ouverture du triac, état ON/OFF, puissance solaire max du jour, durée de routage ; énergie routée estimée si `radiateur_w` est renseigné
- 🌤️ **Météo & soleil** : entités Météo-France de HA, prévision à +3 h, lever / coucher du soleil calculés localement
- 🖥️ **Interface** : 2 pages (toucher pour changer, retour auto après 20 s), rétroéclairage éteint la nuit / réduit le soir / réveil tactile 30 s
- Si Home Assistant est perdu, les valeurs passent à `--` (aucune valeur périmée) et l'écran ne redémarre pas (`reboot_timeout: 0s`)

### 🧱 Architecture

```
Shelly EM ──┐
F1ATB ──────┼─► Home Assistant ──(API ESPHome)──► ESP32 CYD (affichage lambda C++)
MS-A2 ──────┤
Météo-France┘
```

### 🔌 Entités Home Assistant utilisées

Toutes se règlent dans le bloc `substitutions` de [`Lcd_parents_HA.yaml`](esphome/Lcd_parents_HA.yaml) (`ha_*`) : adaptez-les à vos noms d'entités.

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

### 📡 Présence Bluetooth (optionnelle, version HA)

`Lcd_parents_HA.yaml` contient une détection de présence BLE de deux téléphones (iBeacon émis par l'appli Home Assistant Companion, Android) : bloc `esp32_ble_tracker` en bas du fichier et deux `ble_presence`.

- Nécessite l'appli Companion sur les téléphones. **Sans elle, retirer ces blocs** (et les substitutions `ble_*`).
- Le BLE consomme de la RAM sur un CYD (pas de PSRAM) : voir [`docs/notes.md`](docs/notes.md).

---

## 📦 Fichiers à ajouter (non versionnés, communs aux deux versions)

Les YAML référencent des polices et des images à placer à côté, dans le dossier ESPHome :

- `fonts/boldfont.ttf`, `fonts/materialdesignicons-webfont.ttf`
- `img/battery_1.png`, `acova.png`, `sunrise.png`, `sunset.png`, `linky.png`, `solaire.png`

## 🔐 Secrets

Copier [`esphome/secrets.yaml.example`](esphome/secrets.yaml.example) en `secrets.yaml` et le renseigner. Ce fichier est ignoré par git (`.gitignore`). La version autonome a besoin en plus de `mqtt_user` et `mqtt_password`.
