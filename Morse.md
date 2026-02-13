8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

Franco a programmé un codeur Morse

<img width="351" height="634" alt="image" src="https://github.com/user-attachments/assets/94c4e375-cdcb-4642-ac73-f9bd3dcdc254" />

Repair Café en Morse

https://github.com/user-attachments/assets/b73be2f3-86e3-4de0-afa5-2382e14378f1

# Transmission de la voix

<img width="328" height="235" alt="image" src="https://github.com/user-attachments/assets/d18f3856-bddb-4198-84ea-6cdc87a00f82" />

utilisation du micro INMP441

<img width="438" height="514" alt="image" src="https://github.com/user-attachments/assets/964b4909-d179-4b77-9d66-6e7287c7a3e8" />

https://www.instructables.com/ESP32-Mic-Testing-With-INMP441-and-DumbDisplay/

Solution : ESP32 en périphérique Bluetooth (BLE ou A2DP)
1. Configurer l'ESP32 :
    - Lire l'audio de l'INMP441 (I2S).
    - Transmettre l'audio via Bluetooth (BLE ou A2DP).
2. Smartphone :
    - Recevoir l'audio et le lire.

Exemple avec ESP32 et Bluetooth Classic (A2DP)
L'ESP32 envoie l'audio en Bluetooth vers le smartphone (comme un microphone Bluetooth).

Code Exemple (ESP32 + A2DP)

#include <BluetoothA2DPSource.h>
#include <driver/i2s.h>

BluetoothA2DPSource a2dp_source;
const char* ssid = "ESP32-Audio";

void setup() {
  // Config I2S (INMP441)
  i2s_config_t i2s_config = {
    .mode = (i2s_mode_t)(I2S_MODE_MASTER | I2S_MODE_RX),
    .sample_rate = 44100,
    .bits_per_sample = I2S_BITS_PER_SAMPLE_16BIT,
    .channel_format = I2S_CHANNEL_FMT_ONLY_LEFT,
    .communication_format = I2S_COMM_FORMAT_I2S,
    .intr_alloc_flags = ESP_INTR_FLAG_LEVEL1,
    .dma_buf_count = 8,
    .dma_buf_len = 1024,
  };

  i2s_pin_config_t pin_config = {
    .bck_io_num = GPIO_NUM_18,   // SCK
    .ws_io_num = GPIO_NUM_25,    // WS
    .data_out_num = GPIO_NUM_26, // SD
  };

  i2s_driver_install(I2S_NUM_0, &i2s_config, 0, NULL);
  i2s_set_pin(I2S_NUM_0, &pin_config);

  // Config A2DP
  a2dp_source.start(ssid, i2s_read);
}

void loop() {
  // L'audio est transmis en Bluetooth
}


Smartphone
1. Active le Bluetooth.
2. Recherche "ESP32-Audio" et connecte-toi.
3. Utilise une app audio (ex : "SoundSource" sur iOS/Android) pour écouter.

Alternative : BLE avec app dédiée
Si A2DP ne fonctionne pas, utilise BLE pour envoyer l'audio à une app spécifique (ex : "BLE Microphone" sur Play Store).



1. [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
1. [Lampe connectée](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3%A9e-LED-multicolore)
1. [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
1. [ Lire-sa-consommation-avec-un-module-PZEM](https://github.com/arnaudrco/exemples/wiki/Lire-sa-consommation-avec-un-module-PZEM)
1. [ Lire sa consommation avec un esp relié au compteur LINKY](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp)
1. [un réseau sans logiciel de domotique avec MQTT](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT)
1. [un répéteur wifi](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
1. [les logiciels de domotique](https://github.com/arnaudrco/exemples/wiki/Domotique#automatismes)
1. [Pour aller plus loin pour connaître sa consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)
