<h2>Asset Tracking par RSSI BLE - Relais en Duo</h2>
<h2>Introduction</h2>
<p><strong>Élan Santé</strong> est un système IoT gamifié conçu dans un contexte de <strong>rééducation physique</strong>. Il met en scène un relais entre deux participants :</p>
<ul>
<li>🚴 Un <strong>pédaleur</strong> sur un home trainer fixe, dont les constantes vitales sont monitorées en temps réel</li>
<li>🏃 Un <strong>coureur</strong> qui effectue un parcours physique dans le bâtiment ISIS, détecté checkpoint par checkpoint grâce au <strong>RSSI BLE</strong></li>
</ul>
<p>Le Groupe C est responsable de la brique <strong>Asset Tracking</strong> : détecter la position du coureur dans le bâtiment en mesurant la force du signal Bluetooth (RSSI) entre un périphérique BLE et des bornes Arduino fixes, puis transmettre ces données via MQTT vers un dashboard Node-RED hébergé sur Raspberry Pi.</p>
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

Le flow reçoit les RSSI des 3 bornes via MQTT, compare les valeurs pour déterminer dans quelle salle se trouve le coureur, puis envoie le résultat au dashboard via WebSocket.
 
| Nœud | Rôle |
|---|---|
| **Init / Reset** | Initialise ou remet à zéro l'état au démarrage |
| **Messages Arduino (MQTT)** | Reçoit les RSSI des 3 bornes en temps réel |
| **Comparer RSSI et décider la salle** | Détermine la salle avec le signal le plus fort |
| **Messages bruts / Etat envoyé** | Nœuds debug pour vérifier les données |
| **JSON string pour WS** | Formate les données en JSON pour le dashboard |
| **Dashboard Relais en duo** | Affiche la présence et le RSSI par salle |
| **WebSocket IN/OUT** | Envoie l'état en temps réel à tous les clients connectés |
 
<img width="690" height="330" alt="Capture d’écran, le 2026-04-24 à 10 38 34" src="https://github.com/user-attachments/assets/898c89c9-df8f-4325-8eaf-17000432cdc3" />

---
## Explications du code
 
Le code source complet est joint au rapport. Voici les deux points à bien comprendre avant de le réutiliser.
 
**1. Initialiser le WiFi avant le BLE**
 
Sur l'Arduino R4, WiFi et BLE partagent la même puce radio. Il est impératif d'initialiser et de connecter complètement le WiFi et le MQTT avant de démarrer le BLE. La connexion MQTT agit naturellement comme délai de stabilisation.
 
```cpp
connectToWiFi();
connectToMQTTBroker(); // connexion complète avant de toucher au BLE
if (!BLE.begin()) { Serial.println("Erreur BLE !"); while (1); }
BLE.scan();
```
 
**2. Publier le meilleur RSSI détecté**
 
Plutôt que de prendre la première valeur venue, on parcourt tous les beacons visibles et on ne garde que le signal le plus fort. Si aucun beacon n'est détecté, on publie `-100` par convention.
 
```cpp
int bestRssi = -100;
BLEDevice peripheral = BLE.available();
while (peripheral) {
  if (peripheral.localName().endsWith("Beacon"))
    if (peripheral.rssi() > bestRssi)
      bestRssi = peripheral.rssi();
  peripheral = BLE.available();
}
mqtt_client.publish(mqtt_topic, String(bestRssi).c_str());
```
 
---
 
C'est tout ce qu'il faut retenir. Le reste du code est standard et suit la structure habituelle Arduino + MQTT.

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
## Critique

* Le RSSI est instable par nature 

Faire tourner WiFi et BLE simultanément sur l'Arduino R4 a été notre principal problème technique. La puce radio gère les deux protocoles mais pas sans contraintes. L'ordre d'initialisation est critique et des instabilités peuvent apparaître. Un ESP32 aurait été plus adapté : il gère nativement les deux protocoles en parallèle et est conçu pour ce type d'usage IoT.

* Pas de retour pour le coureur

Le coureur n'a aucun moyen de savoir si la borne l'a bien détecté. 

* Dépendance totale à l'infrastructure de l'enseignant

Sans le routeur et le switch fournis, le système ne fonctionne pas. Les Arduino ne peuvent pas joindre le Raspberry Pi si le réseau change.

---
## Ouverture

* Ajouter une LED ou un buzzer sur chaque borne
* Réduire la latence de détection
* Conserver l'historique des sessions

