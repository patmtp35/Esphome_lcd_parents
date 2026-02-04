![1770209167494](https://github.com/user-attachments/assets/40eef2d1-30c4-4422-82fb-b1c044988802)

# 📟 ESPHome – Afficheur Énergie & Batterie (Shelly / MS-A2 / MQTT) independant de toutes domotique

Afficheur ESPHome basé sur un écran 20 x 240 2.8" LCD (CYD) Resistif permettant de visualiser en temps réel :

- la production solaire
- la consommation EDF
- les flux batterie ↔ maison
- l’état et le SOC de la batterie (MS-A2 maître + esclave)
- la météo (via MQTT)
- des graphiques historiques (page 2)

---

## ✨ Fonctionnalités

### 🔋 Batterie
- SOC batterie total (maître + esclave)
- Remplissage graphique **aligné pixel-perfect** avec l’icône batterie
- Indication CHARGE / DÉCHARGE / VEILLE
- Flèche directionnelle cohérente batterie ↔ maison
- Bargraph de puissance batterie (±4.4 kW)

### ⚡ Énergie
- Production solaire
- Consommation EDF
- Injection réseau
- Bargraphs instantanés
- Graphe historique lissé (120 points)

### 🌤️ Météo
- Température, humidité, pression (a +3H)
- Icônes météo MDI
- Parsing JSON MQTT optimisé (faible charge CPU)

### 🖥️ Interface
- Multi-pages (navigation interne)
- Couleurs dynamiques selon les états
- Fonts personnalisées + Material Design Icons
- Optimisé pour ESP32-S3 

---

## 🧱 Architecture générale

- **ESPHome**
- **MQTT** pour :
  - MS-A2 (maître + esclave)
  - Routeur énergie (F1ATB)
  - Météo
- **HTTP** pour Shelly
- **Display lambda C++** pour le rendu graphique

---



