8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/c58d7210-4ac1-4ed9-b0b3-e529657a02cd)

# un Pico zéro pas plus gros qu'une carte SD 

Pas riche en mémoire avec 2 Mo mais le RP2040 zero est miniature ; il a une LED colorée en GPIO 16

* 2 × SPI
* 2 × I2C
* 2 × UART
* 4 × 12-bit ADC 
* 16 × PWM 

https://www.electroschematics.com/raspberry-pi-2/

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/675583af-f648-483e-8339-dba8c9cf4597)

# montage sans soudure

## led de couleur

Une bibliothèque est nécessaire pour la diode LED. Le fichier ws2812.py est disponible [ici](https://github.com/anumby-source/raspberry-pico/blob/main/ws2812.py) à charger dans le pico 

    from ws2812 import WS2812
    import utime
    import machine
    BLACK = (0, 0, 0)
    RED = (255, 0, 0)
    YELLOW = (255, 150, 0)
    GREEN = (0, 255, 0)
    CYAN = (0, 255, 255)
    BLUE = (0, 0, 255)
    PURPLE = (180, 0, 255)
    WHITE = (255, 255, 255)
    COLORS = (BLACK, RED, YELLOW, GREEN, CYAN, BLUE, PURPLE, WHITE)

    #led = WS2812(12,1)#WS2812(pin_num,led_count)
    led = WS2812(16,1)#WS2812(pin_num,led_count)

    while True:
      print("Beautiful color")
      for color in COLORS: 
         led.pixels_fill(color)
         led.pixels_show()
         utime.sleep(0.2)

En modifiant la broche de la LED [premier-montage-sans-composant-big-ben](https://github.com/anumby-source/raspberry-pico/wiki/Python#premier-montage-sans-composant-big-ben)

Pas de diode power j'ai ajouté une couleur pour les dizaines pour [big ben](https://github.com/anumby-source/raspberry-pico/blob/main/zero.py)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/8a4d4fde-f46b-465d-a8d2-9ae9ca92b853)

23° Big Ben sonne 3 fois !

https://github.com/anumby-source/raspberry-pico/assets/90700891/dc0fd236-9b02-44ca-a17f-e27683adf57b

1. [Python](https://github.com/anumby-source/raspberry-pico/wiki/Python)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
* [ Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [ Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
* [ Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
* [ Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)

[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)