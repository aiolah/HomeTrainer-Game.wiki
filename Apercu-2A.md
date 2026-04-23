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
