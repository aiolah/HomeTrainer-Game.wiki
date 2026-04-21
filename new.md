Dans ce wiki, nous présentons le **système de monitoring santé** développé dans le cadre du module *Capteurs sur le vivant* en **4ᵉ année du cycle ingénieur à l’ISIS**.  
Nous sommes **Yasmine, Inès et Meriem**, et ce projet a été réalisé en vue de son intégration au **Home Trainer**, qui sera développé au second semestre.

---

## Présentation du projet

Notre système surveille en temps réel l’état **physique et émotionnel** d’un cycliste grâce à cinq capteurs médicaux :

- **Électrocardiogramme (ECG)**
- **Oxymètre de pouls**
- **Gyroscope** - détection des chutes
- **Capteur GSR** - niveau de stress
- **Buzzer d’alerte**

L’**Arduino Uno R4 WiFi** collecte les données et les transmet via le protocole **MQTT** vers un dashboard **Node-RED**, permettant :

- une **visualisation instantanée**
- un **contrôle à distance**

---

## Enjeux et concepts clés abordés

Ce projet illustre plusieurs notions majeures de l’**Internet des Objets (IoT)** :

- acquisition de données physiologiques via des capteurs
- traitement embarqué sur microcontrôleur
- communication sans fil via **MQTT**
- création d’interfaces utilisateur en **temps réel**

Il met en évidence la capacité à :

- détecter automatiquement des situations critiques  
  *(chute, stress élevé)*
- **réagir en conséquence**
<img width="900" height="300" alt="nodered" src="https://github.com/user-attachments/assets/7fa6eed0-9cf6-4b7f-a4ed-f4c833dc7c07" />
<img width="900" height="300" alt="nodered2" src="https://github.com/user-attachments/assets/0c540f63-5f36-450f-8915-f1e493ad7c10" />
<img width="400" height="300" alt="montage final" src="https://github.com/user-attachments/assets/f63aa5b1-8d45-4b03-8590-3f08ad5b7c2e" />
