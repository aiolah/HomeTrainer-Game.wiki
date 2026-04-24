## Introduction
Ce projet consiste en la conception d’un système IoT interactif basé sur une carte microcontrôleur Arduino/ESP32, capable de mesurer le rythme cardiaque en temps réel à l’aide d’un capteur de pulsations. En parallèle, un Home Trainer permet de récupérer des données de vitesse.

Les données collectées (fréquence cardiaque et vitesse) sont transmises via le protocole MQTT à un broker hébergé sur un Raspberry Pi. Elles sont ensuite traitées et visualisées dans Node-RED, permettant un suivi en temps réel grâce à un tableau de bord interactif.

L’application Bfree est utilisée pour récupérer les données de vitesse du Home Trainer et les intégrer au système. Une application de jeu développée en JavaScript exploite ensuite ces données via des WebSockets afin de proposer une interaction dynamique et en temps réel avec l’utilisateur.

Le dispositif s’inscrit dans une approche ludique inspirée de l’univers du jeu vidéo. Au démarrage, une séquence sonore emblématique issue de The Legend of Zelda accompagne l’utilisateur. Un bouton physique permet de lancer la mesure, tandis qu’une LED et un buzzer fournissent un retour immédiat lors de la détection des battements cardiaques.

Le jeu reçoit via des websockets la vitesse du HomeTrainer et avance sur l'écran. Le rythme cardiaque s'affiche également à l'écran et un coeur s'anime à chaque battement détecté. Dans l'interface, le joueur avance sous forme d'un vélo vu de haut. Il peut, en tournant le guidon, récupérer des bonus sous forme de pièces. Un son est joué à chaque fois qu'il récolte une pièce. Des obstacles se trouvent également sur la route du joueur comme des rochers ou des piétons. Si le joueur les percute, il perd des points. Un son est aussi joué quand le joueur percute un rocher. Les bonus et les obstacles sont dessinés de manière aléatoire dans le canvas.<br>
Quand un coéquipier active les balises BLE avec son téléphone, le nom de la salle détectée s'affiche dans le jeu. Un son de cloche est également joué. Le joueur gagne des points bonus pour chaque salle détectée.

Enfin, en fonction de la fréquence cardiaque moyenne calculée, le système déclenche automatiquement différentes mélodies inspirées de Star Wars.

<br>
<img width="867" height="663" alt="Photo Iot" src="https://github.com/user-attachments/assets/678c8fa8-03c1-4f8f-967a-95ad4ddc34b8" />
<br>
<img width="867" height="auto" alt="jeu_js_cropped" src="https://github.com/user-attachments/assets/89d95317-827e-4083-bca9-eddd72effdb0" />
<br>

## Diagrammes du projet

### Topic homeTrainerCastres3/speed
<img width="1323" height="574" alt="image" src="https://github.com/user-attachments/assets/a1c5147c-52d4-4f97-aff3-428c17a4ef3f" />

### Topic homeTrainerCastres/Group2-A/Cœur
<img width="1182" height="630" alt="image" src="https://github.com/user-attachments/assets/478be43c-1c92-4b94-9457-fb7fe5117886" />

### Topic homeTrainerCastres/Group2-A/Bouton
<!-- <img width="1228" height="220" alt="bouton" src="https://github.com/user-attachments/assets/63add383-ac7f-441d-a459-718294e59180" />-->
<img width="1150" height="206" alt="Topic Bouton (1)" src="https://github.com/user-attachments/assets/d5e39764-e7cb-4e98-9517-3c5946c6858d" />

### Topic homeTrainerCastres/Group2-A/AverageBPM
<img width="998" height="249" alt="AverageBPM" src="https://github.com/user-attachments/assets/7dde2254-c36d-4670-a53b-9e186e03eb2b" />

### Topic homeTrainerCastres/Group2-A/StopMeasure
<!-- <img width="1355" height="398" alt="StopMeasure" src="https://github.com/user-attachments/assets/19cc72c8-291c-4724-91c1-4c464e1c45d0" />-->
<img width="1150" height="338" alt="Topic StopMeasure (1)" src="https://github.com/user-attachments/assets/b3c824c7-0229-43e0-be28-15768081b531" />

## Prérequis
* Vous devez posséder un HomeTrainer (vélo d’entraînement)
* Vous devez installer l’application Bfree ainsi que son environnement TypeScript pour récupérer les valeurs de vitesse du HomeTrainer
* Vous devez installer/créer une application qui vous permettra de récupérer en webSocket les valeurs des différents capteurs
* Vous devez posséder un Raspberry Pi pour héberger les services nécessaires au projet (MQTT & Node-RED)
* Vous devez être familiarisé avec ESP32 / Arduino – notamment la programmation de base et la configuration des broches à l’aide des fiches techniques des composants.
* Vous devez avoir une carte ESP32 correctement configurée dans l’IDE Arduino ou l'IDE VisualStudioCode (via PlatformIO) et être capable de compiler et téléverser le firmware.
* Vous devez disposer d’un réseau WiFi fonctionnel pour connecter l’ESP32 à Internet.
* Vous devez savoir utiliser des composants électroniques de base : capteur de pulsations KY039HS, bouton poussoir, LEDs (avec la résistance adéquate) et le haut-parleur GT520.
* Vous devez comprendre ce qu’est le protocole MQTT et le fonctionnement du modèle publication/abonnement.
* Comprendre le fonctionnement des WebSockets pour la communication en temps réel entre le serveur et les interfaces clientes
* Vous devez avoir accès à un broker MQTT local (Mosquitto sur Raspberry Pi) pour l’échange des données.
* Vous devez avoir Node-RED installé sur un Raspberry Pi afin de traiter, visualiser et afficher les données de fréquence cardiaque sur un tableau de bord.
* Des connaissances de base en IoT (objets connectés) sont recommandées.

- [Installer Node-RED sur le Raspberry Pi](https://randomnerdtutorials.com/install-node-red-raspberry-pi/)
- [Installer Mosquitto sur le Raspberry Pi](https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/)
- Librairie à inclure dans PlatformIO : PubSubClient
## Les composants nécessaires

Voici la liste des composants nécessaire au projet : 
| Composant | Référence / Modèle | Rôle dans le projet |
|----------|-------------------|---------------------|
| Home Trainer | [Home Trainer Tacx Flow Smart](https://www.garmin.com/fr-FR/p/690890/) | Génère les données de vitesse via les capteurs |
| Carte microcontrôleur | [Arduino UNO R4 Mini WiFi](https://docs.arduino.cc/resources/datasheets/ABX00087-datasheet.pdf) | Cerveau du système : acquisition du rythme cardiaque, gestion du bouton, des LEDs, du haut-parleur et communication WiFi/MQTT |
| Raspberry Pi | [Raspberry PI 4 Model B](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) | Sert de serveur local : héberge le broker MQTT (Mosquitto) pour la gestion des messages et Node-RED pour le traitement, la visualisation et la transmission en temps réel des données vers les interfaces utilisateur |
| Capteur de pulsations | [KY-039 HS](https://joy-it.net/files/files/Produkte/SEN-KY039HS/SEN-KY039HS-Manual-21-05-19.pdf) | Mesure du rythme cardiaque par détection optique (capteur infrarouge) |
| Bouton poussoir | [Fonctionnement du bouton](https://arduino.blaisepascal.fr/le-bouton-poussoir/) | Démarrage de la prise de mesure du pouls |
| LEDs | [LED + résistance (≈380 Ω)](https://arduino.blaisepascal.fr/cabler-une-led/)| Indication visuelle lors de la détection d’un battement cardiaque |
| Haut-parleur / Buzzer | [GT520](https://www.gotronic.fr/pj2-38027-gt0520-3116.pdf) | Restitution sonore : battements cardiaques et lecture de mélodies. Potentiomètre de volume inclus |
| Broker MQTT (Mosquitto) | Broadcast (via Internet) | Transmission des données de rythme cardiaque et de la vitesse du HomeTrainer vers Node-RED |
| Câbles | [Grove / Dupont](https://makeradvisor.com/tools/jumper-wires-kit-120-pieces/) | Connexion des composants à la carte Arduino |
| Breadboard | — | Prototypage et montage sans soudure |
| Alimentation | USB / 5V | Alimentation de la carte Arduino et des composants |

## Tableaux des connexions et câblages

| Composant | Broche du composant | Broche Arduino | Remarque |
|---------|---------------------|---------------|----------|
| Capteur de pulsations KY-039 HS | VCC | 5V | Alimentation du capteur |
| Capteur de pulsations KY-039 HS | GND | GND | Masse commune |
| Capteur de pulsations KY-039 HS | Signal (OUT) | A0 | Lecture analogique du pouls |
| LED | Anode (+) | D13 | LED s’allume à chaque battement détecté |
| LED | Cathode (–) | GND (via résistance ~380 Ω) | Résistance de protection |
| Bouton poussoir | Borne 1 | D10 | Détection appui bouton |
| Bouton poussoir | Borne 2 | GND | Utilisation de INPUT_PULLUP |
| Haut-parleur / Buzzer GT520 | S | D7 | Sortie sonore (tone) |
| Haut-parleur / Buzzer GT520 | VCC | 5V | Alimentation du buzzer |
| Haut-parleur / Buzzer GT520 | GND | GND | Masse |
| Breadboard | Rail + | 5V | Distribution alimentation |
| Breadboard | Rail – | GND | Masse commune |

## Schéma électrique

![Circuit Arduino_final_final](https://github.com/user-attachments/assets/e1ccb791-e200-4dda-89fb-e934761161d1)

## Flows Node-Red

<img width="1250" height="auto" alt="flow_node_red_global" src="https://github.com/user-attachments/assets/3f0546f7-d8c2-4bc2-b6b0-609213d431e5" />
<br>
<img width="500" height="auto" alt="flow_node_red_vitesse" src="https://github.com/user-attachments/assets/34ec0645-6b1b-4599-b119-7de88c8b7f04" />
<br>
<img width="1000" height="auto" alt="Dashboard_NodeRed_cropped" src="https://github.com/user-attachments/assets/be37372d-dbd6-40a1-acec-ebbc4b6e09de" />

## Explications du code

### Application Bfree

Notre application Bfree reprend le code source de [la démo officielle](https://bfree.vercel.app/) et comporte quelques modifications fournies par notre cher professeur.

### Code Arduino

Le code de l'Arduino principal permet de jouer des mélodies (Star Wars et Zelda), détecter quand le bouton du circuit est pressé en gérant les rebonds, récupérer le pouls depuis le capteur et le publier via MQTT.

### Jeu en JS

Le jeu développé en Javascript est construit sur un canvas. Le vélo, les pièces et les obstacles sont dessinés au fur et à mesure du jeu. Un son est joué lorsqu'une pièce est ramassée, quand un obstacle est percuté et quand une salle est détectée par le coéquipier.

#### Websockets

6 connexions websockets sont ouvertes au chargement du script. Les websockets permettent de récupérer les valeurs de la vitesse, du pouls, de la SpO2, de l'angle du guidon du HomeTrainer, de la température et des salles détectées.

Chaque websocket est configuré et géré de cette façon :

```js
// Connexion au websocket
const ws = new WebSocket("ws://192.168.0.227:1880/ws/speed");
ws.onopen = function () {
  console.log("Connecté au WebSocket pour la vitesse");
};
// Détection des messages
ws.onmessage = function (event) {
  console.log("Message WebSocket reçu:", event.data);
  // Affichage de la valeur reçue dans le DOM
  try {
    const data = JSON.parse(event.data);
    if (data.speed !== undefined) {
      speedInput.value = data.speed;
      console.log("Vitesse mise à jour à:", data.speed);
    } else {
      console.warn("Message sans champ 'speed':", data);
    }
  } catch (e) {
    // Si ce n'est pas JSON, traiter comme valeur numérique directe
    const speed = parseFloat(event.data);
    if (!isNaN(speed)) {
      speedInput.value = speed;
      console.log("Vitesse mise à jour à (valeur directe):", speed);
    } else {
      console.error("Message non reconnu:", event.data);
    }
  }
};
// Gestion des erreurs
ws.onerror = function (error) {
  console.error("Erreur WebSocket:", error);
};
// Fermeture du websocket
ws.onclose = function () {
  console.log("Connexion WebSocket fermée");
};
```

#### Animation coeur

Un code spécifique a été développé pour ajouter une animation sur le coeur ❤️ quand on reçoit une valeur BPM. Une classe CSS est ajoutée dès que l'on reçoit la valeur. Le coeur s'agrandit puis rétrécit. La classe CSS est supprimée au bout de 600 ms, ce qui correspond à la durée de l'animation. Ainsi, le coeur ne s'anime qu'une seule fois et non en continu.

```js
// --- Code JS
// Ajout de la classe pour déclencher l'animation
heart.classList.add("heart-animation");

// Suppression de la classe dès que l'animation est terminée
setTimeout(() => {
    heart.classList.remove("heart-animation");
}, 600);
```

```css
/* -- Code CSS */
.heart-animation {
  animation: pulse 0.6s ease infinite;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.3); }
  100% { transform: scale(1); }
}
```

#### Détection des salles

Un code a également été développé lors de la détection d'un téléphone par un des Arduino positionné dans les salles. Le défi était de ne détecter une salle qu'une seule fois.

```js
// Chargement de la page
let timeOutSalle101 = false;
let timeOutSalle107 = false;
let timeOutSalleB012 = false;

let mapSalles = new Map();
mapSalles.set("101", timeOutSalle101);
mapSalles.set("107", timeOutSalle107);
mapSalles.set("B012", timeOutSalleB012);

// Dans websocket
let rooms = data.rooms
console.log(rooms);

for(let room of rooms)
{
  // Salle validée car téléphone suffisamment proche de l'Arduino
  if(room.present && room.status == "Validé ✅" && room.rssi > -40)
  {
    let roomName = room.room;
    let timeOutRoomDetected = mapSalles.get(roomName);
    console.log(roomName + " timeout = " + timeOutRoomDetected);

    // Si la salle n'a  pas déjà été détectée, on l'affiche
    if(!timeOutRoomDetected)
    {
      // On définit la salle comme étant détectée pour qu'elle ne puisse être détectée qu'une seule fois
      console.log("Salle " + roomName + " détectée !!!!");
      timeOutRoomDetected = true;
      mapSalles.set(roomName, timeOutRoomDetected);

      // Affichage du nom de la salle détectée dans le DOM
      addFloatingText(`Salle ${roomName} détectée ! +100`, "turquoise");
      // Son de cloche
      doorBellSound.play();
      // Augmentation du score
      score += 100;
    }
  }
}
```

## Intégration dans le projet global et perspectives d’amélioration

Notre montage s’intègre dans un projet plus global de Home Trainer orienté vers la rééducation de cyclistes ayant subi un accident. L’objectif est de proposer un suivi en temps réel de l’effort du patient à travers la mesure de la fréquence cardiaque et de la vitesse, tout en rendant l’expérience plus engageante grâce à des retours visuels et sonores.

Le système repose sur une architecture connectée utilisant un Raspberry Pi, un broker MQTT tel que Mosquitto et Node-RED pour le traitement et la visualisation des données. Cette approche permet une intégration relativement simple dans un environnement IoT plus large.

Cependant, certaines adaptations seraient nécessaires pour une utilisation réelle en contexte de rééducation. Tout d’abord, la fixation du capteur de pouls doit être améliorée. En l’état, la mesure manque de fiabilité lorsque le capteur est mal positionné sur le doigt. Une solution mécanique plus stable (pince, gant ou capteur intégré) permettrait d’obtenir des données plus précises et exploitables.

Par ailleurs, il serait pertinent d’augmenter ou de mieux contrôler la résistance du Home Trainer afin d’adapter l’effort aux capacités du patient. Cela permettrait un suivi plus personnalisé et progressif dans le cadre d’un programme de rééducation.

---

## Ouvertures et évolutions possibles

Plusieurs pistes d’amélioration peuvent être envisagées afin d’enrichir le système :

- Le développement d’une interface web personnalisée utilisant des WebSockets permettrait un affichage en temps réel plus flexible et ergonomique que celui proposé par défaut dans Node-RED.  
- L’ajout de systèmes de gestion de profils utilisateurs (par exemple via RFID) offrirait une personnalisation avancée des sessions. Les paramètres comme les seuils de fréquence cardiaque pourraient être adaptés en fonction de l’âge, du niveau sportif ou des objectifs de rééducation.  
- Il serait également possible de personnaliser davantage l’expérience utilisateur, notamment en permettant le choix des retours sonores (musique en cas de réussite ou d’échec).

---

## Critiques et limites du système

Malgré son bon fonctionnement global, le système présente certaines limites.

Le capteur de pulsations constitue un point critique : les mesures obtenues ne sont pas toujours fiables, avec des valeurs parfois aberrantes (200 à 500 BPM). Il apparaît que les données se stabilisent uniquement après une durée de mesure relativement longue (environ une minute), ce qui limite la réactivité du système.

D’un point de vue logiciel, la gestion du temps aurait pu être optimisée. Actuellement, celle-ci repose sur un nœud d’injection dans Node-RED. Une approche plus cohérente aurait consisté à gérer le chronomètre directement côté microcontrôleur (Arduino/ESP32), puis à publier le temps écoulé via MQTT. Cela aurait permis de centraliser la logique métier côté acquisition et de simplifier le traitement dans Node-RED.

Enfin, bien que l’utilisation de MQTT avec Mosquitto apporte modularité et robustesse, certaines optimisations restent possibles, notamment dans la structuration des flux de données ou dans la réduction du nombre de connexions WebSockets côté client. Ces connexions pourraient être regroupées en une seule connexion qui recevrait toutes les valeurs en une seule fois.