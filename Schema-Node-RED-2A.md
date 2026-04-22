## Flow Node-RED — Traitement temps réel

Le flux Node-RED illustre le traitement en temps réel des données transmises par 
l'Arduino via le protocole **MQTT**.
<img width="500" height="500" alt="diagrammeDescriptif" src="https://github.com/aiolah/HomeTrainer-Game/blob/main/images/node-red.png">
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