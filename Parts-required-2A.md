# Composants nécessaires
Ce projet fait appel à plusieurs composants électroniques soigneusement sélectionnés pour répondre aux besoins du système :

- un microcontrôleur WiFi pour l'acquisition et la transmission des données
- des capteurs embarqués sur le guidon pour détecter le mouvement et surveiller l'état physiologique du cycliste
- des éléments de connectique et de prototypage pour l'assemblage du circuit

---

## Composants principaux

---

### Arduino Uno R4 WiFi — Microcontrôleur

Base du système, assure :
- l'acquisition des données de tous les capteurs (I2C + GPIO)
- la communication WiFi via le protocole MQTT
- le traitement embarqué (calibration, intégration angulaire)
- la publication des données vers Node-RED

---

### MPU-6050 — Gyroscope & Accéléromètre (angle du guidon)
Utilisé pour :
- mesurer l'angle de braquage du guidon en temps réel
- calculer l'orientation par intégration de la vitesse angulaire
- se calibrer automatiquement au démarrage sur 300 échantillons

Le MPU-6050 est fixé sur le guidon du vélo et connecté à l'Arduino via le bus I2C 
(SDA/SCL). L'angle calculé est publié sur MQTT à **10 Hz** pour piloter la direction 
dans le jeu vidéo.

---

### MAX30102 — Oxymètre, fréquence cardiaque & température
Permet de mesurer :
- la fréquence cardiaque (BPM) par photopléthysmographie infrarouge
- la saturation en oxygène (SpO₂)
- la température corporelle

Le MAX30102 est connecté en I2C à l'adresse `0x57`. Le cycliste pose le doigt sur 
le capteur pour déclencher la mesure.
---

### Application Micro Blue Remote — Manette Bluetooth

Utilisée dans la première phase du projet pour :
- contrôler la direction du vélo virtuel depuis un smartphone
- envoyer les commandes de direction via Bluetooth à l'Arduino R4
- valider la chaîne de communication avant l'intégration du gyroscope

> ⚠️ Cette solution a été **remplacée en Phase 2** par le gyroscope MPU-6050 fixé 
directement sur le guidon, pour un contrôle plus naturel et précis.

---

## Accessoires & prototypage

| Composant | Rôle |
|-----------|------|
| Breadboard 170 points | Assemblage des composants |
| Câbles Dupont M-F | Connexions capteurs ↔ Arduino |
| Câbles Dupont M-M | Connexions sur breadboard |
| Résistance 220 Ω | Limitation courant LED |
| Câble USB-C | Alimentation et programmation Arduino |
| Raspberry Pi | Héberge Mosquitto + Node-RED |
