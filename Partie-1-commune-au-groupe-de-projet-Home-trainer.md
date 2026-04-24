Notre projet consiste à combiner un HomeTrainer à des capteurs médicaux et un jeu afin de permettre à des patients d'effectuer une rééducation ludique et sécurisée. Le patient peut être soutenu par un coéquipier qui a pour mission de trouver des balises.<br>
Ce projet comporte plusieurs composants différents : un HomeTrainer, plusieurs Arduino, un Raspberry Pi, un dashboard Node-Red et plusieurs applications web. Il utilise également la technologie BLE (Bluetooth Low Energy).<br>
Ce wiki présente le projet dans sa globalité ainsi que le travail réalisé par 3 groupes. Ces travaux ont ensuite été reliés en fin de projet afin de réaliser une démonstration complète et fonctionnelle.

## Liens importants

- [Présentation PowerPoint](https://github.com/aiolah/HomeTrainer-Game/blob/main/docs/pr%C3%A9sentation.pdf)
- [Vidéo de démonstration](https://youtu.be/Rg0O5Y-oVFU?si=pgNljIGtQTKe1vHW)
- [Code source complet](https://github.com/aiolah/HomeTrainer-Game)
- [Procédure d'installation](#procédure-dinstallation)
  - [Première étape : HomeTrainer](#première-étape--hometrainer)
  - [Deuxième étape : Installation de l'application Bfree](#deuxième-étape--installation-de-lapplication-bfree)
  - [Troisième étape : Configuration du Raspberry Pi](#troisième-étape--configuration-du-raspberry-pi)
  - [Quatrième étape : Installation du jeu](#quatrième-étape--installation-du-jeu)
  - [Cinquième étape : Préparer l'Arduino principal](#cinquième-étape--préparer-larduino-principal)
  - [Sixième étape : Configurer plusieurs Arduino](#sixième-étape--configurer-plusieurs-arduino)
  - [Septième étape : Let's play !](#septième-étape--lets-play-)

## Procédure d'installation

**IMPORTANT : Pour que toutes ces étapes fonctionnent, le Raspberry Pi et les PC doivent être connectés au même réseau wi-fi.**

### Première étape : HomeTrainer

1. Installer le HomeTrainer
2. Brancher l'alimentation du HomeTrainer
3. Vérifier que le bluetooth est bien activé sur le HomeTrainer

### Deuxième étape : Installation de l'application Bfree

Sur un premier PC :

1. Installer [Nodejs](https://nodejs.org/en/download/) (v.20.9 minimum) et Next.js (`npm install next`)
2. Installer [l'application Bfree](https://github.com/aiolah/HomeTrainer-Game/tree/main/bfree-application) du projet
3. Build l'application avec `npm run build` dans un terminal
4. Lancer l'application avec la commande `npm start`
5. Se rendre sur http://localhost:3000/ pour accéder à l'application
6. Activer le bluetooth du PC

### Troisième étape : Configuration du Raspberry Pi

1. Paramétrer le Raspberry Pi pour qu'il puisse envoyer des websockets
2. Installer [Node-Red](https://randomnerdtutorials.com/install-node-red-raspberry-pi/)
3. Importer la [configuration node-red](https://github.com/aiolah/HomeTrainer-Game/blob/main/config-node-red/node_red_config.json) du projet dans Node-Red
4. Déployer les noeuds

### Quatrième étape : Installation du jeu

Sur un second PC :

1. Installer le [jeu JS](https://github.com/aiolah/HomeTrainer-Game/tree/main/game-js) du projet
2. Ouvrir le fichier index.html
3. Vérifier que la connexion aux websockets fonctionne bien dans la console du navigateur (Ctrl + Maj + I)
4. Cliquer sur l'interface pour autoriser le script JS à émettre des sons

### Cinquième étape : Préparer l'Arduino principal

1. Réaliser le circuit du projet avec tous les composants nécessaires
2. Fixer le circuit sur le HomeTrainer
3. Télécharger [le code et la configuration](https://github.com/aiolah/HomeTrainer-Game/tree/main/main-arduino) de l'Arduino du projet
4. Installer PlatformIO
5. Installer les librairies suivantes :
   - PubSubClient
   - MPU6050.h
   - DFRobot_BloodOxygen_S.h
6. Brancher l'Arduino au second PC avec un câble USB
7. Lancer le script `main.cpp`

### Sixième étape : Configurer plusieurs Arduino

1. Télécharger le script [code_arduino.ino](https://github.com/aiolah/HomeTrainer-Game/blob/main/arduino-ble/code_arduino.ino) du projet
2. L'installer sur les Arduino sélectionnés
3. Positionner les Arduino dans plusieurs pièces différentes
4. Installer l'application nRF Connect sur votre téléphone
5. Activer le bluetooth de votre appareil et configurer l'application

### Septième étape : Let's play !

1. Sur le dashboard Node-Red, spécifier une durée de séance
2. Une fois la durée enregistrée, appuyer sur le bouton du circuit
3. Lancer un Ride sur l'application Bfree
4. Pédaler avec le HomeTrainer
5. Le vélo doit avancer dans le jeu
6. Récupérer le plus de bonus possibles et éviter les obstacles<br>
6 bis. Dans le même temps, un coéquipier doit réaliser un parcours pour que tous les Arduino préalablement positionnés détectent son téléphone.
7. La séance est finie !

## Architecture globale
<img width="1028" height="618" alt="Architecture drawio" src="https://github.com/user-attachments/assets/c5ddebd8-552f-49ea-88b6-ff972662b8a1" />
