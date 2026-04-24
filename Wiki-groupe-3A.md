<img width="1000" height="300" alt="composants" src="https://github.com/aiolah/HomeTrainer-Game/blob/main/images/archi2.jpeg" />

# Introduction

Dans ce wiki, nous présentons le système de contrôle du guidon et de monitoring 
physiologique développé dans le cadre du projet **Home Trainer Connecté** en 4ᵉ 
année du cycle ingénieur à l'ISIS.

Nous sommes **Meriam BEN ALI**, **Eya REJEB** et **Neirouz ATTIA**, et ce sous-projet constitue la partie 
**Groupe 3-A** du Home Trainer, dont l'objectif est d'instrumenter le guidon du vélo 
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
| MAX30102 Oxymètre      | Mesure rythme cardiaque |
| MPU6050                | Gyroscope + accéléromètre |
| Breadboard 830 points  | Support de prototypage |
| Câbles Dupont M-M      | Connexions sur breadboard |
| Câbles Dupont M-F      | Connexions capteurs |
| Câble USB-C            | Alimentation Arduino |
| Raspberry Pi            | Héberge Mosquitto + Node-RED |

---
<img width="1000" height="300" alt="composants" src="https://github.com/aiolah/HomeTrainer-Game/blob/main/images/archi2.jpeg" />

---
# Prérequis

Avant de commencer ce projet, vous devez installer et comprendre plusieurs outils essentiels liés à l'IoT, au prototypage électronique et aux capteurs physiologiques.
Cette page centralise les ressources nécessaires pour préparer votre environnement.

---

## 1️⃣ Installation & outils logiciels

### Environnement de développement
- **Visual Studio Code**  
  => Télécharger : https://code.visualstudio.com/download

### Comprendre la communication MQTT
- **Introduction au protocole MQTT**  
  => https://nicolassinger.gitlab.io/revealjs/talks/IoT/MQTT/

### Comprendre Node-RED
- **Présentation et concepts de Node-RED**  
  => https://nicolassinger.gitlab.io/revealjs/talks/IoT/nodered/

### Installer Node-RED sur votre machine
- **Guide officiel d’installation (Windows)**  
  => https://nodered.org/docs/getting-started/windows

### Créer un premier dashboard
- **Tutoriel officiel : flow + dashboard**  
  => https://nodered.org/docs/tutorials/first-flow
---

## 2️⃣ Matériel — Prototypage de base

### Microcontrôleur
- **Arduino Uno R4 WiFi**  
  => https://cdn.sparkfun.com/assets/e/3/c/f/5/ABX00087-datasheet.pdf

### Connectique & support
- Breadboard **830 points**  
- Câbles Dupont **M-M**  
- Câbles Dupont **M-F**
---

## 3️⃣ Capteurs

### MPU6050 — Gyroscope & accéléromètre
- Pour apprendre I2C + mesure du mouvement  
- Documentation 
  => https://cdn.sparkfun.com/datasheets/Components/General%20IC/PS-MPU-6000A.pdf?

### MAX30101 — Oxymètre
- Guide SparkFun  
  => https://learn.sparkfun.com/tutorials/sparkfun-photodetector-max30101-hookup-guide/all
---
# Composants nécessaires
Ce projet fait appel à plusieurs composants électroniques soigneusement sélectionnés pour répondre aux besoins du système :

- un microcontrôleur WiFi pour l'acquisition et la transmission des données
- des capteurs embarqués sur le guidon pour détecter le mouvement et surveiller l'état physiologique du cycliste
- des éléments de connectique et de prototypage pour l'assemblage du circuit

## Composants principaux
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

---
# Les branchements

## 🔌 Branchement des composants

Cette section présente la méthode de câblage du système, les précautions essentielles 
à respecter ainsi qu'un tableau de correspondance des pins et des photos du montage.

## Règles de sécurité — À respecter en priorité

Avant toute manipulation :

- **TOUJOURS** débrancher l'alimentation avant de câbler
- Vérifier la polarité (VCC / GND) deux fois
- Ne **JAMAIS** brancher du 5V sur un pin 3.3V (MPU-6050 et MAX30102 fonctionnent en 3.3V)
- Faire valider le montage avant la première mise sous tension

## Points d'attention par composant

### Arduino Uno R4 WiFi

| Risque identifié | Conséquence | Prévention |
|-----------------|-------------|------------|
| Court-circuit 5V → GND | Carte détruite | Vérifier câblage avant branchement USB |
| Tension > 5V sur pin digital | Grillage du pin | Ne pas dépasser 5V |
| Courant > 40mA par pin | Destruction du pin | Utiliser résistance de limitation (220Ω sur LED) |
| Courant total > 200mA (3.3V) | Régulateur HS | Alimenter MPU-6050 et MAX30102 en 3.3V uniquement |

## Procédure de montage sécurisée

### 1️⃣ Préparation
- Vérifier l'état des composants
- Installer la breadboard
- Lire la documentation des capteurs
- Réaliser un schéma de câblage avant toute manipulation

### 2️⃣ Câblage hors tension
- Placer l'Arduino (débranchée)
- Connecter les **GND** d'abord
- Puis les **VCC** (3.3V pour MPU-6050 et MAX30102)
- Vérifier l'absence de court-circuit
- Câbler les signaux en dernier (`SDA → A4`, `SCL → A5`)
- Photographier le montage

### 3️⃣ Validation
- Présenter le schéma + montage
- Obtenir validation

### 4️⃣ Mise sous tension progressive
- Brancher l'Arduino seule
- Vérifier la LED Power
- Ajouter les capteurs un par un :
  **MPU-6050 → MAX30102 → Bouton → LED → Buzzer**
- Tester entre chaque ajout via le **Serial Monitor**

## Schéma explicatif de branchement

<img width="881" height="513" alt="circuit" src="https://github.com/aiolah/HomeTrainer-Game/blob/main/images/branchement.jpeg" />
<img width="881" height="513" alt="circuit" src="https://github.com/aiolah/HomeTrainer-Game/blob/main/images/branchement.png" />

> Ce schéma permet d'identifier rapidement les connexions entre l'Arduino et les capteurs.
---
## Flow Node-RED — Traitement temps réel

Le flux Node-RED illustre le traitement en temps réel des données transmises par 
l'Arduino via le protocole **MQTT**.
<img width="500" height="500" alt="diagrammeDescriptif" src="https://github.com/aiolah/HomeTrainer-Game/blob/main/images/flow_node_red_meriem_neirouz_eya.png">
## Architecture du flux

Pour chaque capteur, un **nœud d'entrée MQTT indépendant** reçoit les mesures et 
les redistribue en parallèle vers plusieurs destinations :

| Donnée | Capteur source |
|--------|---------------|
| Angle de braquage du guidon | MPU-6050 |
| Fréquence cardiaque (BPM) | MAX30102 |
| Saturation en oxygène (SpO₂) | MAX30102 |
| Température corporelle | MAX30102 |

Chaque nœud alimente simultanément :
- un nœud **debug** — pour la surveillance
- un nœud **WebSocket** — pour le jeu vidéo
- un nœud **dashboard** (jauge ou graphique) — pour la visualisation en temps réel

## Amélioration envisageable

Actuellement, les données sont transmises au jeu et au dashboard **sans vérification 
préalable**. Un nœud de fonction intermédiaire pourrait être inséré dans le flux 
pour filtrer les valeurs aberrantes avant redistribution :

| Donnée | Condition de rejet | Raison |
|--------|-------------------|--------|
| BPM | = 0 ou > 200 | Valeurs physiologiquement impossibles |
| Angle guidon | < −30° ou > +30° | Éviter les sauts brusques dans le jeu |
| SpO₂ | < 50% | Erreur de lecture du MAX30102 |

> ⚠️ Ce filtrage permettrait d'améliorer la **stabilité du jeu** et la **fiabilité 
du dashboard**, en évitant qu'une mauvaise lecture capteur ne perturbe l'expérience 
du cycliste.
---
# Explication du code

## 1. Configuration WiFi et MQTT

### Code correspondant :
```cpp
const char *ssid             = "RouterIotFIA4";
const char *password         = "RouterIotFIA4!";
const char *mqtt_broker      = "192.168.0.168";
const char *mqtt_topic_angle = "hometrainer/angle";
const char *mqtt_topic_spo2  = "hometrainer/spo2";
const char *mqtt_topic_bpm   = "hometrainer/bpm";
const char *mqtt_topic_temp  = "hometrainer/temp";
const int   mqtt_port        = 1883;

WiFiClient   arduinoClient;
PubSubClient mqtt_client(arduinoClient);
```

- Définit le SSID et le mot de passe WiFi du réseau local.
- Définit l'adresse IP du broker MQTT Mosquitto hébergé sur le Raspberry Pi.
- Déclare les 4 topics MQTT utilisés pour publier les données des capteurs.
- Initialise les clients WiFi et MQTT pour la communication.

---

## 2. Connexion WiFi

### Code correspondant :
```cpp
void connectToWiFi() {
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500); Serial.print(".");
  }
  Serial.println("\nWiFi connecté - IP : " + WiFi.localIP().toString());
}
```

- Tente de se connecter au réseau WiFi.
- Attend tant que la connexion n'est pas établie.
- Affiche l'adresse IP locale une fois connecté.

---

## 3. Connexion MQTT

### Code correspondant :
```cpp
void connectToMQTTBroker() {
  while (!mqtt_client.connected()) {
    if (mqtt_client.connect(client_id.c_str())) {
      Serial.println("Connecté !");
    } else {
      Serial.print("Échec rc="); Serial.println(mqtt_client.state());
      delay(5000);
    }
  }
}
```

- Tente de se connecter au broker MQTT Mosquitto avec un identifiant client unique basé sur l'adresse MAC.
- Réessaie toutes les 5 secondes en cas d'échec.

---

## 4. Initialisation des capteurs

### Code correspondant :
```cpp
// MPU-6050
Wire.begin();
mpu.initialize();
if (mpu.testConnection()) Serial.println("MPU-6050 connecté !");
```

```cpp
// MAX30102
while (false == MAX30102.begin()) {
  Serial.println("init fail! Check wiring / I2C mode / power");
  delay(1000);
}
MAX30102.sensorStartCollect();
```

- **MPU-6050** : initialise le bus I2C et vérifie la connexion avec le capteur.
- **MAX30102** : initialise le capteur d'oxymétrie et démarre la collecte des données physiologiques. Boucle jusqu'à ce que l'initialisation réussisse.

---

## 5. Lecture et traitement du MPU-6050 (angle du guidon)

### Code correspondant :
```cpp
int16_t ax, ay, az, gx, gy, gz;
mpu.getMotion6(&ax, &ay, &az, &gx, &gy, &gz);

float angle = constrain(((ax / 16384.0) - 1.0) * 90.0, -45, 45);
mqtt_client.publish(mqtt_topic_angle, String(angle, 1).c_str());
```

- Lit les 6 valeurs brutes du capteur (accéléromètre + gyroscope) via I2C.
- Calcule l'angle de braquage du guidon à partir de l'accélération sur l'axe X.
- La valeur `16384.0` correspond à la sensibilité du capteur en mode ±2g.
- Contraint l'angle entre **−45° et +45°** avant publication.
- Publie l'angle sur le topic `hometrainer/angle` toutes les **100 ms**.

---

## 6. Lecture et traitement du MAX30102

### Code correspondant :
```cpp
MAX30102.getHeartbeatSPO2();

int   spo2      = MAX30102._sHeartbeatSPO2.SPO2;
int   heartbeat = MAX30102._sHeartbeatSPO2.Heartbeat;
float temp      = MAX30102.getTemperature_C();

mqtt_client.publish(mqtt_topic_spo2, String(spo2).c_str());
mqtt_client.publish(mqtt_topic_bpm,  String(heartbeat).c_str());
mqtt_client.publish(mqtt_topic_temp, String(temp, 1).c_str());
```

- Déclenche la mesure combinée fréquence cardiaque + SpO2 par photopléthysmographie (PPG).
- Récupère séparément le **BPM**, la **saturation en oxygène (SpO₂)** et la **température corporelle**.
- Publie les 3 valeurs sur leurs topics MQTT respectifs toutes les **4 secondes**.

---

## 7. Boucle principale (loop)

```cpp
void loop() {
  if (!mqtt_client.connected()) connectToMQTTBroker();
  mqtt_client.loop();

  // Angle toutes les 100ms
  if (now - lastPublishTime >= 100) { ... }

  // BPM + SpO2 + Température toutes les 4s
  if (now - lastHeartRateTime >= 4000) { ... }
}
```

- Vérifie en permanence la connexion MQTT et se reconnecte si nécessaire.
- Gère deux temporisations indépendantes :
  - **100 ms** pour l'angle du guidon (réactivité du jeu)
  - **4 secondes** pour les données physiologiques (temps de traitement du MAX30102)
- Affiche toutes les valeurs dans le Serial Monitor pour le suivi et le débogage.
---
# Éléments complémentaires

## Intégration au projet Home Trainer

Le système développé (gyroscope MPU-6050, oxymètre MAX30102, manette Bluetooth) est 
directement intégré au projet global **Home Trainer** pour contrôler le jeu vidéo et 
suivre en temps réel les paramètres physiologiques du cycliste pendant l'entraînement.

Les données de **BPM, SpO₂ et température** sont envoyées au dashboard Node-RED et 
au jeu vidéo pour visualiser l'effort du cycliste, tandis que **l'angle du guidon** 
pilote la direction du vélo virtuel en temps réel.
## Phase de couplage avec les Groupes 3-B et 3-C

Une phase d'intégration a été réalisée pour assembler les trois sous-projets en un 
système cohérent. Le flow Node-RED du **Groupe 3-A** a été enrichi pour accueillir 
les données des deux autres groupes.

### Intégration avec le Groupe 3-B

Le topic `homeTrainerCastres3/speed` publié par le **Home Trainer Tacx** est reçu 
dans notre flow et retransmis via WebSocket (`/ws/speed`) vers le jeu vidéo.

C'est ainsi que la **vitesse de pédalage réelle** du cycliste fait avancer le vélo 
dans le jeu, en complément de notre angle de guidon.

### Intégration avec le Groupe 3-C

Le Groupe 3-C a développé un système de **bornes BLE** (Arduino avec `ArduinoBLE`) 
qui scannent en continu les beacons Bluetooth à proximité et publient leur RSSI sur 
MQTT (`isisChallenge/borne/`).

Notre flow Node-RED reçoit ces signaux, compare les RSSI des trois salles 
(**101, 107, B012**) et détermine la salle où se trouve le cycliste.

Quand une salle est détectée avec un signal suffisamment fort, le jeu :
- affiche un **message flottant**
- attribue **+100 points** au score du joueur

Le tout est affiché dans un dashboard Node-RED dédié appelé **"Relais en duo"**, 
qui affiche en temps réel :
- la salle détectée
- le statut de chaque borne
- la force du signal RSSI

## Ouverture

Plusieurs améliorations sont envisageables pour faire évoluer le système :

- Support de doigt rigide pour le MAX30102 — Fixer le capteur dans un support de doigt rigide afin de réduire l'impact des vibrations du vélo sur la qualité du signal PPG et obtenir des mesures physiologiques plus fiables.

- Communication BLE pour le contrôle de direction — Remplacer le WiFi/MQTT par du BLE natif (module intégré à l'Arduino UNO R4 WiFi) pour réduire la latence du contrôle de direction dans le jeu.

- Intégration d'une carte RFID — Permettre l'identification du cycliste avant l'utilisation du Home Trainer :
  - associer chaque entraînement à un profil utilisateur spécifique
  - charger automatiquement des seuils d'alerte BPM personnalisés
  - conserver un historique des performances par utilisateur


- Notification de détection de passage — Une notification push sur smartphone ou un bip sonore sur l'Arduino confirmerait le passage sans avoir à regarder l'écran du jeu.

- Authentification MQTT — Remplacer allow_anonymous true par un système identifiants/mot de passe pour sécuriser le broker en dehors du réseau local.

- Persistance des données — Coupler Node-RED à InfluxDB + Grafana pour conserver l'historique des sessions d'entraînement.


## Critique — Limites du système

Le système présente certaines limites identifiées lors des tests :

- Drift du gyroscope — Après quelques minutes de pédalage, l'angle dérive et le cycliste doit replacer le guidon en position neutre pour recalibrer, ce qui interrompt l'expérience de jeu.

- SpO₂ dégradée en mouvement — Le MAX30102 nécessite un doigt immobile pour être précis. Les vibrations du vélo affectent la qualité du signal infrarouge et produisent des valeurs instables.

- IP codée en dur — L'adresse IP du broker est codée dans le firmware Arduino et dans les fichiers du jeu JavaScript. Sur un réseau différent, il faut recompiler le firmware et modifier manuellement les fichiers, ce qui rend le déploiement peu flexible.

- Sécurité réseau — Le broker Mosquitto est en allow_anonymous, acceptable sur le réseau local fermé (RouterIotFIA4) mais inadmissible en environnement ouvert.

- Code monolithique — Tout le firmware est dans un seul fichier .ino. Séparer la gestion WiFi, MQTT, MPU-6050 et MAX30102 en classes ou fichiers distincts améliorerait la maintenabilité.
