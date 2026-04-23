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
- un retour sonore adaptatif selon la fréquence cardiaque mesurée

---

## Enjeux et concepts clés abordés

Ce projet illustre plusieurs notions majeures de l'**Internet des Objets (IoT)** :

- acquisition de données inertielles et physiologiques via des capteurs embarqués
- communication sans fil via **WiFi / MQTT**
- passerelle temps réel **MQTT → WebSocket** avec Node-RED

Il met en évidence la capacité à :

- traduire un geste physique (braquage du guidon) en commande numérique dans un jeu
- surveiller l'effort du cycliste et adapter le retour sonore en conséquence

<img width="900" height="300" alt="nodered" src="https://github.com/user-attachments/assets/7fa6eed0-9cf6-4b7f-a4ed-f4c833dc7c07" />
<img width="900" height="300" alt="nodered2" src="https://github.com/user-attachments/assets/0c540f63-5f36-450f-8915-f1e493ad7c10" />