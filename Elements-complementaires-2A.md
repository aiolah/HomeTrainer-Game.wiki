# Éléments complémentaires

## Intégration au projet Home Trainer

Le système développé (gyroscope MPU-6050, oxymètre MAX30102, manette Bluetooth) est 
directement intégré au projet global **Home Trainer** pour contrôler le jeu vidéo et 
suivre en temps réel les paramètres physiologiques du cycliste pendant l'entraînement.

Les données de **BPM, SpO₂ et température** sont envoyées au dashboard Node-RED et 
au jeu vidéo pour visualiser l'effort du cycliste, tandis que **l'angle du guidon** 
pilote la direction du vélo virtuel en temps réel.

---

## Phase de couplage avec les Groupes 2-B et 2-C

Une phase d'intégration a été réalisée pour assembler les trois sous-projets en un 
système cohérent. Le flow Node-RED du **Groupe 2-A** a été enrichi pour accueillir 
les données des deux autres groupes.

### Intégration avec le Groupe 2-B

Le topic `homeTrainerCastres3/speed` publié par le **Home Trainer Tacx** est reçu 
dans notre flow et retransmis via WebSocket (`/ws/speed`) vers le jeu vidéo.

C'est ainsi que la **vitesse de pédalage réelle** du cycliste fait avancer le vélo 
dans le jeu, en complément de notre angle de guidon.

### Intégration avec le Groupe 2-C

Le Groupe 2-C a développé un système de **bornes BLE** (Arduino avec `ArduinoBLE`) 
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

---

## Ouverture

Plusieurs améliorations sont envisageables

- **Améliorer la mesure physiologique** en fixant le MAX30102 dans un support de doigt 
rigide, afin de réduire l'impact des vibrations du vélo sur la qualité du signal PPG.

- **Passer en communication BLE** pour remplacer le WiFi/MQTT et réduire la latence 
du contrôle de direction dans le jeu, en exploitant le module BLE natif de l'Arduino 
UNO R4 WiFi.

- **Intégrer une carte RFID** afin de permettre l'identification du cycliste avant 
l'utilisation du Home Trainer. Cette fonctionnalité pourrait servir à :
  - associer chaque entraînement à un profil utilisateur spécifique
  - charger automatiquement des seuils d'alerte BPM personnalisés
  - conserver un historique des performances par utilisateur

- **Améliorer le retour lors de la détection d'une salle** une notification push sur smartphone ou un bip sonore sur l'Arduino de la borne permettrait de confirmer le passage sans avoir à regarder l'écran du jeu.

---

## Critique

Le système présente certaines limites :

- **Drift du gyroscope** — Après quelques minutes de pédalage, l'angle dérive et le 
cycliste doit replacer le guidon en position neutre pour recalibrer, ce qui interrompt 
l'expérience de jeu.

- **SpO₂ dégradée en mouvement** — Le MAX30102 nécessite un doigt immobile pour être 
précis. Les vibrations du vélo affectent la qualité du signal infrarouge et produisent 
des valeurs instables.

- **IP codée en dur** — L'adresse IP est codée dans le firmware Arduino et dans le jeu 
JavaScript. Sur un réseau différent, il faut recompiler le firmware et modifier 
manuellement les fichiers, ce qui rend le déploiement peu flexible.