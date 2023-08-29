8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/c58d7210-4ac1-4ed9-b0b3-e529657a02cd)

# Le raspberry pico 

Le [raspberry](https://www.raspberrypi.com/documentation/microcontrollers/rp2040.html) pico est très économique (4 euros environ). Un clone existe pour 2 euros ! 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/390ed211-4be9-452b-9995-fb8d56d133ea)

Le clone a 3 boutons et une diode LED tricolore

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/151ac0bc-a3f7-4a26-a94f-1b0ce6637439)

Il est très économique. Jouons avec pour réparer ou refaire de nouveaux jouets avec ce module plein de boutons et une drôle de led qui prend toutes les couleurs 

https://github.com/anumby-source/raspberry-pico/assets/90700891/479d17c9-26f7-4227-b2de-3c9ebf60305d

## plan constructeur du module

Ce modèle est peu documenté ; la diode multicolore est pin 23 ; documentation  [ici](https://wiki.seeedstudio.com/XIAO-RP2040-with-MicroPython/)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/80366eca-0ce6-4fe1-b772-d1e3ddf7132e)

En appuyant sur BOOT : cliquez sur BOOT tout en le branchant sur la prise USB pour faire apparaître le contenu du pico

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/443d73cc-8c2e-4244-88e0-a57ff2035cb5)

Le contenu version constructeur est réduit à 2 fichiers ; ajouter au minimum le [logiciel](https://github.com/arnaudrco/CROUS-micro-python/tree/main/Python)  micropython ou  [circuitpython](https://circuitpython.org/board/vcc_gnd_yd_rp2040/)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/a3d48d94-a278-4883-9c81-8bfc32361d57)

La diode led bleue interne de ce modèle est sur l'entrée 25 au lieu de 2 sur les modèles britanniques (Pin 25). En ajoutant micropython comme dans les raspberry pico , je fais clignoter la diode led interne

    # clignote

    from machine import Pin
    import time

    led = Pin(25, Pin.OUT)
    led.value(1)

    while True:
          led.value(1)
          time.sleep(2)
          led.value(0)
          time.sleep(1)

Comment avoir la température ? le pico possède un capteur de température interne dans la puce. J'utilise le convertisseur analogique vers digital ( ADC ) ; je peux avoir sa valeur ( 0 à 65535 )

    # lire la température
    from machine import ADC

    while True:
         sensor_temp = ADC(4)
         temperature = sensor_temp.read_u16() 
         print (temperature)

La valeur de sortie du convertisseur est brute ; il faut l'étalonner pour avoir des degrés ; pour rajouter un écran j'ai ajouté un affichage [ici](https://github.com/anumby-source/raspberry-pico/wiki#affichage)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/56175f52-bab0-4b47-88b3-497c34a562fc)

Une bibliothèque est nécessaire pour la diode LED. Le fichier ws2812.py est disponible [ici](https://github.com/anumby-source/raspberry-pico/blob/main/ws2812.py) à charger dans le pico 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/17870a3a-881b-4d83-b5df-00cb372173eb)


     from ws2812 import WS2812
     import utime
     import machine
     power = machine.Pin(11,machine.Pin.OUT)
     power.value(1)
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
     led = WS2812(23,1)#WS2812(pin_num,led_count)

     while True:
         print("Beautiful color")
         for color in COLORS: 
             led.pixels_fill(color)
             led.pixels_show()
             utime.sleep(0.2)

## Premier montage sans composant Big Ben

Comment réaliser avec ce module un montage sans composant pour donner la température ? Big Ben sonne des coups d'horloge pour les heures. Nous allons utiliser la led bleue "power" pour afficher la température par le nombre de flash des unités : 1 pour 1 degré ou 21 degrés , 2 pour 2 degrés ou 21 degrés 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/7f22e38d-c515-44fa-aee0-41aa79ba99e5)

Nous utilisons la led de couleur : nous pouvons faire varier la couleur avec une  roue de couleur ( wheel) variant du rouge chaud au bleu froid.

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/d9463748-b5f3-4597-b80c-a7e333e0338c)

Le programme utilise la librairie de la led (ws2812) : wheel() varie de 0 à 255 et retourne une matrice (R,G,B) avec les trois couleurs 

     # roue de couleur de rouge > vert > bleu
     for pos in range (255):
         led.pixels_fill(led.wheel(pos))
         led.pixels_show()

Pico pour lire la température avec des bips pour les unités (3 pour 23 degrés ) et la couleur (rampe de couleur ) sur la LED code [ici](https://github.com/anumby-source/raspberry-pico/blob/main/temperature.py)

https://github.com/anumby-source/raspberry-pico/assets/90700891/e08c4a4c-3c95-4d25-b614-ec482bed10fc

Le schéma complet de ce clone

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/3feb8761-dfac-41bc-a0dc-d7b33e1d734f)

Un micro logiciel spécifique [ici](https://circuitpython.org/board/vcc_gnd_yd_rp2040/)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/fdd359fe-48cf-4f40-b137-d3c1c0d98310)

## circuitpython

Le fonctionnement sous circuitpython est très différent au démarrage que micropython ; circuitpython a certains avantages pour les librairies de composants comme ceux vendus par Adafruit [ici](https://andywarburton.co.uk/2023/i-asked-chatgpt-which-is-better-circuitpython-or-micropython/). 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/d96bb334-e6a0-4dbe-a2fa-f4f9c7ddeaa0)

### lecteur MP3 avec circuitpython

Le son n'est pas fort sans amplificateur 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/e5e399c5-661a-4d0a-96f0-775f389d2398)

Le code proposé par [Adafruit](https://www.hackster.io/news/adafruit-s-kattni-rembor-shows-how-easy-it-is-to-play-mp3s-on-a-raspberry-pi-pico-via-circuitpython-f93e7b02956c)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/8260cbb6-46a3-461e-85ca-bb5164767fd5)

    import board, audiomp3, audiopwmio
    audio = audiopwmio.PWMAudioOut(board.GP16)
    decoder = audiomp3.MP3Decoder(open("upbeats.mp3", "rb"))
    audio.play(decoder)
    while audio.playing:
     pass

## Mu

L'interface Mu que je recommande pour circuitpython donne accès directement aux fichiers avec une bonne console de communication nommée REPL (Read Eval Print Loop )

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/b5231c18-6b7a-4133-8f9c-cfe065d7565e)

![Mu](https://github.com/anumby-source/raspberry-pico/assets/90700891/fd8a2f0e-325d-4e98-a91e-9821beed57b6)

Il n'y a pas de bouton "stop" sur Mu : j'utilise le bouton REPL qui lance la console comme pour un arduino. 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/75021dd2-87a3-4b8c-be0c-95691ac0f806)

Thonny a un bouton stop moins efficace. Nous allons voir d'autres interfaces logicielles CROUS

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/4cb7a05a-1cb6-4a99-a775-5761aac2f35c)



# installation 

## installation de l'interface Thonny

Pour Linux https://projects.raspberrypi.org/en/projects/getting-started-with-the-pico/2  nous n'avons pas acces au numero de version et Python n'est pas installé sur le pico ; pour les fans du libre et en attendant que Thonny prenne en compte le RP2040, il faut installer manuellement le dépot UF2 rp2-pico-20210902-v1.17 en le copiant dans le répertoire du RP2040 ; procéder à un reboot RP2040 en appuyant sur le bouton BOOTSEL pour tester le blink sous linux ou le micropython RP2040 pour allumer un feu tricolore. Sur internet de nombreux projets sont portés ou décrits sous forme de vidéos mais sans accéder aux sources : nous proposons de créer ensemble un dépôt avec les fichiers UF2 pour les projets que nous avons testés ou créés

![image](https://github.com/anumby-source/raspberry-pico/blob/main/thonny.png)

## installation des "paquets"

Pas facile pour un nouvel utilisateur à trouver ; les librairies sont dans outils > gérer les paquets ; très pratique pour ajouter des composants 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/ecc3c764-b7a9-4325-8c2d-7b5050b42f5b)

Je rentre le nom du composant (ici neopixel)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/04b03826-b334-4737-8779-15cef028ec6d)

Je peux installer à partir d'un fichier 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/d110aec2-1e37-42ea-a062-ccef7f04bb9e)


## installation de l'interface Arduino1

![image](https://user-images.githubusercontent.com/90700891/191679716-e2161ec8-bb22-42d0-a038-0dcca6ebd8cb.png)


## installation de l'interface Arduino2

![image](https://user-images.githubusercontent.com/90700891/191679558-3800480d-d955-4630-a791-b612149ff53c.png)


# feux

réaliser un feu tricolore [README](https://github.com/anumby-source/raspberry-pico/blob/main/README.md)

![image](https://user-images.githubusercontent.com/90700891/191677661-6b7564fc-ae5b-49f9-b9b0-5f69dbbb2948.png)
 

https://user-images.githubusercontent.com/90700891/155980950-a04d671f-70f1-423b-84cb-ca82caa80e65.mp4

# console 

![image](https://user-images.githubusercontent.com/90700891/191566983-a0c9d86b-397f-4d3c-9434-697bcb1fee7a.png)

amusez vous à transformer le pico en une console de jeux avec les codes [ici](https://github.com/anumby-source/raspberry-pico/tree/main/invader) 

[console de jeux](https://github.com/anumby-source/raspberry-pico/blob/main/invader/read-me-console-jeux.pdf)

# affichage de la température

Un pico relié à un affichage pour lire la température. Pas de capteur : nous utilisons le capteur interne du pico. Pas de soudure : l'afficheur basse consommation OLED se branche directement sur le pico avec une rallonge de câble Dupont femelle-femelle 

![image](https://user-images.githubusercontent.com/90700891/191675969-aa3a8d13-78e8-4aed-9b65-eaced76f28c0.png)

code [ici](https://github.com/anumby-source/raspberry-pico/tree/main/temperature)

affichage de la température avec un montage sans soudure !

# IR 

télécommande sans fil "IR remote" code [ici](https://docs.sunfounder.com/projects/euler-kit/en/latest/pyproject/py_irremote.html)

code [py_irremote ici](https://docs.sunfounder.com/projects/euler-kit/en/latest/pyproject/py_irremote.html)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/3999f611-d611-44eb-a1f1-dca47c415890)

# USB 

amusez vous à transformer votre pico en un périphérique USB pour faire une souris, un clavier ou un piano ! Choisissez la bibliothèque USBHID (human interface device) et amusez vous avec les exemples.

![image](https://user-images.githubusercontent.com/90700891/191679815-5e8cfeca-fba1-43fd-8baa-69d8d4aa7296.png)

le pico prend le contrôle de la souris et la déplace de 100 pixels toutes les secondes : c'est perturbant !

![image](https://user-images.githubusercontent.com/90700891/191679137-63bb14ff-05da-4aa6-8e18-7d3b5cad5ee2.png)

[accès aux codes](https://github.com/anumby-source/raspberry-pico)

# Distance

## calcul de la distance sans soudure 

Nous utilisons le capteur à ultrason [raspberry-pi-pico-ultrasonic-sensor](https://www.tomshardware.com/how-to/raspberry-pi-pico-ultrasonic-sensor). Le montage est sans fil : il suffit de placer le capteur GND devant GND, echo pin 21, trig pin 20

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/dcf8956f-1e44-40d9-afaa-dca7e782be64)

    from machine import Pin, time_pulse_us
    import time

    SOUND_SPEED=340 # Vitesse du son dans l'air
    TRIG_PULSE_DURATION_US=10


    echo_pin = Pin(21, Pin.IN)

    trig_pin = Pin(20, Pin.OUT)

    plus = Pin(19, Pin.OUT)


    plus.value(1)



    while True:
     # Prepare le signal
     trig_pin.value(0)
     time.sleep_us(5)
     # Créer une impulsion de 10 µs
     trig_pin.value(1)
     time.sleep_us(TRIG_PULSE_DURATION_US)
     trig_pin.value(0)

     ultrason_duration = time_pulse_us(echo_pin, 1, 30000) # Renvoie le temps de propagation de l'onde (en µs)
     distance_cm = SOUND_SPEED * ultrason_duration / 20000

     print(f"Distance : {distance_cm} cm")
     time.sleep_ms(500)

## calcul de la distance sans soudure avec un affichage par couleur 

nous utilisons la diode colorée !

[accès aux codes](https://github.com/anumby-source/raspberry-pico/tree/main/ultra-son)

# documentation en pdf

[Périphériques USB sous PICO](https://github.com/anumby-source/raspberry-pico/blob/main/read-me-pico-USB.pdf)

[Des lutins pour programmer des jeux sur esp32](https://github.com/arnaudrco/exemples/blob/main/esp-Sprites/read-me-sprites.pdf)

[un caméleon avec 3 méthodes de colorimétrie](https://github.com/arnaudrco/exemples/blob/main/cameleon/read-me-cameleon.pdf)

[une voiture pour suivre une ligne blanche](https://github.com/anumby-source/jouets/blob/main/voiture-eclairee/read-me-voiture-eclairee.pdf)

[réaliser un afficheur à distance avec un vieil écran VGA](https://github.com/anumby-source/jouets/blob/main/affichage-a-distance/read-me-affichage.pdf)

[mesurer un courant sur place ou à distance](https://github.com/arnaudrco/exemples/blob/main/read-me-boucle-de-courant.pdf)

[Une manette de jeux pour jouer avec la souris sous arduino](https://github.com/arnaudrco/exemples/blob/main/manette-de-jeux-pro/read-me-manette.pdf)

[Une guirlande de Noel sous arduino](https://github.com/arnaudrco/exemples/blob/main/guirlande/read-me-guirlande.pdf)

# références

## jouer à des jeux vidéos

lire Rendering And Display Composition [Doom](https://kilograham.github.io/rp2040-doom/rendering.html)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/8ebda12b-dfe1-4f65-9439-a636295cf5fd)

1. [Zéro déchet](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
* [ Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [ Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
* [ Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
* [ Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)

[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)