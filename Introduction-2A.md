# Introduction

Dans ce wiki, nous présentons le système de contrôle du guidon et de monitoring 
physiologique développé dans le cadre du projet **Home Trainer Connecté** en 4ᵉ 
année du cycle ingénieur à l'ISIS.

Nous sommes **Meriam BEN ALI** ,**Eya REJEB** et **Neirouz ATTIA**, et ce sous-projet constitue la partie 
**Groupe 2-A** du Home Trainer, dont l'objectif est d'instrumenter le guidon du vélo 
pour piloter un jeu vidéo en temps réel.

---

## Présentation du projet

Notre système embarque sur le guidon du home trainer un ensemble de capteurs connectés 
à un **Arduino UNO R4 WiFi**, qui transmettent les données du cycliste en temps réel 
via le protocole **MQTT** :

| Capteur | Rôle |
|---------|------|
| Gyroscope MPU-6050 | Détection de l'angle de braquage du guidon |
| Capteur MAX30102 | Fréquence cardiaque (BPM) et saturation en oxygène (SpO2) |

Les données sont reçues par **Node-RED** (tournant sur Raspberry Pi), qui les 
redistribue via **WebSocket** vers le jeu vidéo, permettant :

- un pilotage en temps réel du vélo virtuel par le guidon physique
- une visualisation instantanée des données physiologiques dans le jeu

---

## Enjeux et concepts clés abordés

Ce projet illustre plusieurs notions majeures de l'**Internet des Objets (IoT)** :

- acquisition de données inertielles et physiologiques via des capteurs embarqués
- communication sans fil via **WiFi / MQTT**
- passerelle temps réel **MQTT → WebSocket** avec Node-RED

Il met en évidence la capacité à :

- traduire un geste physique (braquage du guidon) en commande numérique dans un jeu
- surveiller l'effort du cycliste 

<img width="900" height="300" alt="nodered" src="https://github.com/aiolah/HomeTrainer-Game/blob/main/images/node-red.jpeg" />
<img width="900" height="300" alt="nodered2" src="https://github.com/aiolah/HomeTrainer-Game/blob/main/images/homeTrainer.jpeg" />
---
# Aperçu du Système !

Ce projet repose sur une architecture évolutive développée en trois phases successives, permettant de contrôler un jeu vidéo depuis le guidon d'un home trainer et de monitorer en continu les paramètres physiologiques du cycliste. L'ensemble est orchestré par un Arduino UNO R4 WiFi et les données sont traitées puis redistribuées via Node-RED vers le jeu.


## Objectif du système

- Contrôler la direction du vélo virtuel depuis le guidon physique
- Mesurer les constantes physiologiques du cycliste (BPM, SpO2, température)
- Transmettre les données via WiFi / MQTT vers le jeu et le dashboard Node-RED

<img width="500" height="500" alt="diagrammeDescriptif" src="https://github.com/aiolah/HomeTrainer-Game/blob/main/images/archi.jpeg" />

---

## Architecture des composants

### Arduino Uno R4 WiFi
- Rôle central du système embarqué sur le guidon
- Gère la lecture de tous les capteurs (I2C + GPIO)
- Assure la connexion WiFi
- Publie et reçoit les données via MQTT

### Capteurs physiologiques

- **MPU-6050 (Gyroscope / Accéléromètre)**  
  — mesure l'angle de braquage du guidon par intégration de la vitesse angulaire

- **MAX30102 (Oxymètre)**  
  — mesure la fréquence cardiaque par LEDs infrarouges, la saturation en oxygène (SpO2) et la température corporelle
---

## Matériel requis

| Composant              | Fonction    |
|------------------------|--------------------|
| Arduino Uno R4 WiFi    | Microcontrôleur WiFi intégré |
| MAX30101 Oxymètre      | Mesure rythme cardiaque |
| MPU6050                | Gyroscope + accéléromètre |
| Breadboard 830 points  | Support de prototypage |
| Câbles Dupont M-M      | Connexions sur breadboard |
| Câbles Dupont M-F      | Connexions capteurs |
| Câble USB-C            | Alimentation Arduino |
| aspberry Pi            | Héberge Mosquitto + Node-RED |

---
<img width="1000" height="300" alt="composants" src="https://github.com/aiolah/HomeTrainer-Game/blob/main/images/archi2.jpeg" />
