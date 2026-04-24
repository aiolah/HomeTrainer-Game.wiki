<html><head></head><body><h1>GROUPE 3C - Élan Santé</h1>
<h2>Asset Tracking par RSSI BLE - Relais en Duo</h2>
<hr>
<h2>Introduction</h2>
<p><strong>Élan Santé</strong> est un système IoT gamifié conçu dans un contexte de <strong>rééducation physique</strong>. Il met en scène un relais entre deux participants :</p>
<ul>
<li>🚴 Un <strong>pédaleur</strong> sur un home trainer fixe, dont les constantes vitales sont monitorées en temps réel</li>
<li>🏃 Un <strong>coureur</strong> qui effectue un parcours physique dans le bâtiment ISIS, détecté checkpoint par checkpoint grâce au <strong>RSSI BLE</strong></li>
</ul>
<p>Le Groupe C est responsable de la brique <strong>Asset Tracking</strong> : détecter la position du coureur dans le bâtiment en mesurant la force du signal Bluetooth (RSSI) entre un badge BLE et des bornes Arduino fixes, puis transmettre ces données via MQTT vers un dashboard Node-RED hébergé sur Raspberry Pi.</p>
<img width="869" height="464" alt="Capture d’écran, le 2026-04-24 à 08 57 54" src="https://github.com/user-attachments/assets/34e67b2c-4d6d-4379-935b-e24b73184407" />
<hr>
<h2>Aperçu du projet (Project Overview)</h2>
<h3>Concept</h3>

<p>Le coureur porte son téléphone (Android ou iOS) qui émet un beacon BLE via l'application nRF Connect. Des bornes fixes (Arduino R4 WiFi) placées dans les salles scannent en permanence ce signal et mesurent le RSSI. Plus le signal est fort, plus le coureur est proche de la borne.

Les bornes sont branchées sur secteur via une prise murale et un câble USB, et disposées dans 3 salles différentes du bâtiment ISIS qui constituent le parcours du coureur : les salles B019, 101 et 107. Chaque borne couvre ainsi une zone précise du bâtiment, permettant de détecter le passage du coureur checkpoint par checkpoint tout au long de son relais.</p>

<p>Les bornes transmettent le RSSI via WiFi → MQTT → Raspberry Pi → Node-RED, où un dashboard affiche en temps réel la position du coureur et l'état de chaque salle.</p>

<h3>Diagramme général</h3>
<img width="394" height="386" alt="Capture d’écran, le 2026-04-24 à 08 52 07" src="https://github.com/user-attachments/assets/b044a77f-04dd-483d-9dd4-7f88fd987402" />

<h3>Flow Node-RED</h3>
<img width="1408" height="454" alt="image" src="https://github.com/user-attachments/assets/ebf4fec8-7b3a-4a1a-ad93-a9c2bac306ad" />
<p>Le flow Node-RED est composé des éléments suivants :</p>
<ul>
<li><strong>MQTT in</strong> : reçoit les messages des bornes Arduino sur les topics <code>isisChallenge/borne/B019</code> et <code>isisChallenge/borne/101</code></li>
<li><strong>Inject (Init / Reset)</strong> : initialise ou remet à zéro l'état du dashboard au démarrage</li>
<li><strong>Function "Comparer RSSI et décider la salle"</strong> : compare les RSSI reçus et détermine dans quelle salle se trouve le coureur</li>
<li><strong>Debug "Messages bruts Arduino"</strong> : affiche les messages bruts pour le débogage</li>
<li><strong>Function "JSON string pour WS"</strong> : formate les données en JSON pour l'envoi WebSocket</li>
<li><strong>WebSocket OUT</strong> : envoie les données en temps réel au dashboard HTML</li>
<li><strong>WebSocket IN + Function "Envoyer état au nouveau client"</strong> : renvoie l'état courant à tout nouveau client qui se connecte</li>
</ul>

## Prérequis
 
### Infrastructure réseau (mise en place par l'enseignant)
 
Ce projet repose sur une infrastructure réseau **fournie et configurée par l'enseignant**. L'étudiant qui souhaite reproduire ce projet devra disposer des éléments suivants :
 
| Élément | Détail |
|---|---|
| **Routeur WiFi** | Point d'accès commun auquel se connectent les Arduino et les PC. Dans notre cas : `RouterIoTFIA4` |
| **Switch réseau** | Permet de relier le Raspberry Pi au routeur en filaire (Ethernet) |
| **Raspberry Pi** | Connecté au switch en filaire, héberge Mosquitto et Node-RED |
| **Réseau commun** | Tous les appareils (Arduino, PC, téléphone) doivent être sur le **même réseau local** pour que MQTT fonctionne |
 
> ⚠️ Sans cette infrastructure, les Arduino ne peuvent pas joindre le broker Mosquitto sur le Raspberry Pi.
 
### Installation des outils
 
| Outil | Lien |
|---|---|
| Node-RED sur Raspberry Pi | https://nodered.org/docs/getting-started/raspberrypi |
| Mosquitto MQTT sur Raspberry Pi | https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/ |
| Arduino IDE | https://www.arduino.cc/en/software |
| nRF Connect (Android) | https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp |
| nRF Connect (iOS) | https://apps.apple.com/fr/app/nrf-connect-for-mobile/id1054362403 |
 
### Connaissances recommandées
 
- Bases du protocole **MQTT** (topics, publish, subscribe)
- Bases du **Bluetooth Low Energy** (beacon, RSSI, advertising)
- Notions de **Node-RED** (flow, nœuds, dashboard)
- Programmation **Arduino** en C++
---
## Composants nécessaires (Parts Required)
 
### Matériel principal
 
| Composant | Quantité | Référence | Rôle |
|---|---|---|---|
| Arduino UNO R4 WiFi | 3 | ABX00087 | 3 bornes fixes dans les salles |
| Raspberry Pi (3B+ ou 4) | 1 | — | Héberge Mosquitto + Node-RED |
| Switch réseau | 1 | — | Fourni par l'enseignant |
| Routeur WiFi | 1 | — | Fourni par l'enseignant |
 
### Câblage et alimentation
 
| Composant | Quantité | Rôle |
|---|---|---|
| Câble USB-C | 3 | Alimentation des Arduino sur prise secteur |
| Adaptateur USB secteur | 3 | Brancher les Arduino sur prise murale dans chaque salle |
| Câble Ethernet | 1 | Relier le Raspberry Pi au switch en filaire |
 
### Logiciels et applications
 
| Logiciel | Plateforme | Rôle |
|---|---|---|
| Arduino IDE 2.x | PC Windows/Mac/Linux | Programmer les Arduino |
| nRF Connect | Android / iOS | Émettre le beacon BLE depuis le téléphone |
| MQTT Explorer | PC | Vérifier les données MQTT pendant les tests |
| Node-RED | Raspberry Pi | Orchestration et dashboard |
| Mosquitto | Raspberry Pi | Broker MQTT local |
 
### Bibliothèques Arduino requises
 
| Bibliothèque | Rôle |
|---|---|
| `ArduinoBLE` | Scan BLE et détection des beacons |
| `WiFiS3` | Connexion WiFi (spécifique Arduino R4) |
| `PubSubClient` | Client MQTT pour publier le RSSI |
 
---