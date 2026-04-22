## Introduction
Ce projet repose sur un module basé sur Arduino/ESP32 capable de mesurer le rythme cardiaque en temps réel à l’aide d’un capteur de pulsations. Les données collectées sont transmises via le protocole MQTT vers un broker distant, permettant leur exploitation dans Node-RED et son dashboard web pour le suivi en temps réel.

Le système se lance en musique avec le son d'une ouverture de coffre dans les jeux The Legend of Zelda. Le système intègre également un bouton physique pour lancer la prise de mesure, ainsi qu’un buzzer et une LED pour fournir un retour immédiat à l’utilisateur. En fonction de la fréquence cardiaque moyenne reçue, le module déclenche automatiquement des mélodies emblématiques (thèmes de Star Wars), offrant une interaction ludique et immersive.

<img width="867" height="663" alt="Photo Iot" src="https://github.com/user-attachments/assets/678c8fa8-03c1-4f8f-967a-95ad4ddc34b8" />
