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

## 🧾 Schéma explicatif de branchement

<img width="881" height="513" alt="circuit" src="https://github.com/aiolah/HomeTrainer-Game/blob/main/images/branchement.jpeg" />
<img width="881" height="513" alt="circuit" src="https://github.com/aiolah/HomeTrainer-Game/blob/main/images/branchement.png" />

> Ce schéma permet d'identifier rapidement les connexions entre l'Arduino et les capteurs.