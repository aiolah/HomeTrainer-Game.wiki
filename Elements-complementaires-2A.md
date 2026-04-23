# Éléments complémentaires

## Intégration au projet Home Trainer

Le système développé (gyroscope MPU-6050, oxymètre MAX30102, manette Bluetooth) est 
directement intégré au projet global **Home Trainer** pour contrôler le jeu vidéo et 
suivre en temps réel les paramètres physiologiques du cycliste pendant l'entraînement.

Les données de **BPM, SpO₂ et température** sont envoyées au dashboard Node-RED et 
au jeu vidéo pour visualiser l'effort du cycliste, tandis que **l'angle du guidon** 
pilote la direction du vélo virtuel en temps réel.

Pour une intégration encore plus complète, le système devra être adapté pour :
- s'interfacer avec les données du Home Trainer (vitesse, puissance) fournies 
par le **Groupe 2B**
- synchroniser les mesures physiologiques avec le jeu vidéo

---

## Ouverture

Plusieurs améliorations sont envisageables :

- **Corriger le drift du gyroscope** en fusionnant les données du gyroscope et de 
l'accéléromètre via un **filtre complémentaire** ou un **filtre de Madgwick**, pour 
obtenir un angle absolu stable sans dérive au fil du temps.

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

- **Centraliser toutes ces fonctionnalités** dans une application mobile permettant 
de suivre les paramètres physiologiques, recevoir des alertes et piloter le jeu 
depuis un smartphone.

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

- **Latence réseau** — Le chemin Arduino → WiFi → Mosquitto → Node-RED → WebSocket → 
Jeu peut atteindre **50 à 150 ms**, ce qui est perceptible dans la réactivité de la 
direction du vélo virtuel.