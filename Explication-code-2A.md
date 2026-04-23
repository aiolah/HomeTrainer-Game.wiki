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