Page principale qui décrit le projet global.

## Liens importants

- [Présentation PowerPoint](https://github.com/aiolah/HomeTrainer-Game/blob/main/docs/pr%C3%A9sentation.pdf)
- [Vidéo de démonstration](COLLE_TON_LIEN_VIDEO_ICI)
- [Code source complet](https://github.com/aiolah/HomeTrainer-Game)
- [Procédure d'installation](COLLE_TON_LIEN_ICI)

## Procédure d'installation

### Première étape : Application Bfree

Sur un premier PC :

1. Installer [Nodejs](https://nodejs.org/en/download/) (v.20.9 minimum) et Next.js (`npm install next`)
2. Installer [l'application Bfree](https://github.com/aiolah/HomeTrainer-Game/tree/main/bfree-application) du projet
3. Build l'application avec `npm run build` dans un terminal
4. Lancer l'application avec la commande `npm start`
5. Se rendre sur http://localhost:3000/ pour accéder à l'application

### Deuxième étape : Configuration du Raspberry Pi

1. Paramétrer le Raspberry Pi pour qu'il puisse envoyer des websockets
2. Installer [Node-Red](https://randomnerdtutorials.com/install-node-red-raspberry-pi/)
3. Importer la [configuration node-red](https://github.com/aiolah/HomeTrainer-Game/blob/main/config-node-red/node_red_config.json) du projet dans Node-Red
4. Déployer les noeuds

### Troisième étape : Installation du jeu

Sur un second PC :

1. Installer le [jeu JS](https://github.com/aiolah/HomeTrainer-Game/tree/main/game-js) du projet
2. Ouvrir le fichier index.html
3. Vérifier que la connexion aux websockets fonctionne bien dans la console du navigateur (Ctrl + Maj + I)
4. Cliquer sur l'interface pour autoriser le script JS à émettre des sons

### Quatrième étape : Préparer l'Arduino principal

1. Réaliser le circuit du projet avec tous les composants nécessaires
2. Télécharger [le code et la configuration](https://github.com/aiolah/HomeTrainer-Game/tree/main/main-arduino) de l'Arduino du projet
3. Installer PlatformIO
4. Installer les librairies suivantes :
   - PubSubClient
   - MPU6050.h
   - DFRobot_BloodOxygen_S.h
2. Brancher l'Arduino au second PC avec un câble USB
3. Lancer le script `main.cpp`

## Architecture globale
<img width="1028" height="618" alt="Architecture drawio" src="https://github.com/user-attachments/assets/c5ddebd8-552f-49ea-88b6-ff972662b8a1" />
