8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/c58d7210-4ac1-4ed9-b0b3-e529657a02cd)

Venez dans les associations, ne restez pas toujours chez vous ! Souvent je suis resté bloqué sur un projet malgré les multiples tutos sur internet ou les multiples kits commerciaux me proposant des solutions. Avec très peu de moyens matériels, beaucoup d'astuces, des composants du Proto ou des objets de récupération, en discutant au repair café d'Orsay ou à l'Anumby, je découvre la sobriété même dans le numérique !

# Pico avec l'environnement Arduino

## une belle led colorée pour jouer 

https://github.com/anumby-source/raspberry-pico/assets/90700891/5723fb0a-e353-4aa1-9e54-eb99ef22b975

Pour l'instant, tout l'environnement arduino n'existe pas sur pico ; NeoPixelConnect marche bien ; code [ici](https://github.com/anumby-source/raspberry-pico/tree/main/neo)

    #include <NeoPixelConnect.h>

Nous utilisons la led de couleur : nous pouvons faire varier la couleur.

## Pico pour jouer une mélodie

Le son est rustique ; un buzzer est branché pin 16 ; c'est tout

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/021b54b0-af03-4ba3-8fcb-a121129cd1e5)

La version de l'hymne de l'[Ukraine](https://github.com/anumby-source/raspberry-pico/blob/main/National%20Anthem%20-%20Ukraine.mid) code [ici](https://github.com/anumby-source/raspberry-pico/tree/main/ukraine)

## Pico pour faire un instrument de mesure

Pour avoir un spectre audio sur 2 voies ( droite et gauche ) un pico suffit ; je peux même en faire un [oscilloscope](https://github.com/arnaudrco/exemples/wiki/Oscilloscope)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/271dcec5-da6d-4ca8-baba-49bdd89ccbf1)

## Pico joue de la sirène

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/b1961ce7-c8e0-4ef6-8107-5ca6a3d01012)

Ce n'est pas du mozart encore ; très simple à monter ; un buzzer sur la carte (pin 16) et Pico peut jouer de la musique

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/00f873ac-ce5d-4284-a6f6-76ac353b784f)

    void setup() {
    }
    void loop() {
      for (int i = 100; i < 1000; i += 1) {
        tone(16, i);
        delayMicroseconds(1000);
      }
    }

## Pico a du cœur

Le Pico a 2 coeurs ; je reprends les fichiers >> exemples >> RP2040 ; essayez le programme "multicore" avec 2 boucles loop() et loop1()

     // The normal, core0 setup
     void setup() {
       Serial.begin(115200);
       delay(5000);
     }

     void loop() {
       Serial.printf("C0: Blue leader standing by...\n");
       delay(1000);
     }

     // Running on core1     
     void setup1() {
       delay(5000);
       Serial.printf("C1: Red leader standing by...\n");
     }

     void loop1() {
       Serial.printf("C1: Stay on target...\n");
       delay(500);
     }


les 2 cœurs C0 et C1 répondent simultanément 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/03e930cd-0787-4003-86a0-effd35e3ef74)


# l'environnement Arduino

Le Pico est utilisable avec l'environnement Arduino [ici](https://www.upesy.fr/blogs/tutorials/install-raspberry-pi-pico-on-arduino-ide-software#) en copiant dans les préférences :

     https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/7c4c7268-168b-4e77-8062-b7bbdf80c5db)

J'installe le gestionnaire des cartes

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/b5ef3a87-fb7e-426c-802e-eefc96ecc6ee)

Et je choisis ma carte

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/734362a9-05b2-4117-8bb2-640ec81d1236)


# Linux sur pico

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/4d5ecf8c-65b9-410d-8045-8e43ad65d6d6)

Linux en version minimale avec [fuzix-on-raspberry-pi-pico](https://www.raspberrypi.com/news/how-to-get-started-with-fuzix-on-raspberry-pi-pico/)

# Programme RUST sur pico

Rust : Un langage qui offre à tous le pouvoir de construire des logiciels fiables et efficaces dit le site. Je programme en RUST sur  [pico](https://www.franksworld.com/2022/02/07/rust-runs-on-everything-including-the-raspberry-pi-pico/)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/302d160e-8118-4344-afee-e6c4f0a3ca2b)

Comme dans 2001, l’Odyssée de l’espace : HAL permet de jouer à [rust](https://github.com/anumby-source/jouets/wiki/Rust)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/32487053-fec5-45fc-8cb9-954fb38568f5)


A lire sur le site https://www.repaircafe-orsay.org/reprise-des-activites-dete/

# Le raspberry pico 

Le [raspberry](https://www.raspberrypi.com/documentation/microcontrollers/rp2040.html) pico est très économique (4 euros environ). Un clone existe pour 2 euros ! 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/390ed211-4be9-452b-9995-fb8d56d133ea)

Le clone a 3 boutons et une diode LED tricolore

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/151ac0bc-a3f7-4a26-a94f-1b0ce6637439)

Il est très économique. Jouons avec pour réparer ou refaire de nouveaux jouets avec ce module plein de boutons et une drôle de led qui prend toutes les couleurs 

https://github.com/anumby-source/raspberry-pico/assets/90700891/479d17c9-26f7-4227-b2de-3c9ebf60305d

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

## plan constructeur du module

Ce modèle est peu documenté ; la diode multicolore est pin 23 ; documentation  [ici](https://wiki.seeedstudio.com/XIAO-RP2040-with-MicroPython/)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/80366eca-0ce6-4fe1-b772-d1e3ddf7132e)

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



## Mu

L'interface Mu que je recommande pour circuitpython donne accès directement aux fichiers avec une bonne console de communication nommée REPL (Read Eval Print Loop )

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/b5231c18-6b7a-4133-8f9c-cfe065d7565e)

![Mu](https://github.com/anumby-source/raspberry-pico/assets/90700891/fd8a2f0e-325d-4e98-a91e-9821beed57b6)

Il n'y a pas de bouton "stop" sur Mu : j'utilise le bouton REPL qui lance la console comme pour un arduino. 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/75021dd2-87a3-4b8c-be0c-95691ac0f806)

Thonny a un bouton stop moins efficace. Nous allons voir d'autres interfaces logicielles CROUS

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/4cb7a05a-1cb6-4a99-a775-5761aac2f35c)

# séances CROUS

Des [Montages](https://github.com/anumby-source/jouets/wiki/Montages) ou les 
[jouets](https://github.com/anumby-source/jouets/wiki) sont réalisés en quelques clics en ajoutant un [Processeur](https://github.com/anumby-source/raspberry-pico/wiki#s%C3%A9ances-crous) un  [afficheur](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#%C3%A9cran-nokia-5110) des [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs) des [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/378171bb-a429-47a5-adc0-a199b83fe760)


Le repair café a fait des séances de réparation au CROUS pendant le confinement en rencontrant beaucoup d'étudiants désemparés. Certains avaient des projets numériques. Il existe des kits très bien faits dans le commerce mais souvent peu accessibles. Comment faire simple et avec peu de moyens avec des modules [esp](https://github.com/arnaudrco/CROUS-micro-python/wiki) ou raspberry pico ?

![image](https://user-images.githubusercontent.com/90700891/191741342-31bc7554-f7eb-4a48-9568-5a89696c2955.png)

Amusez vous à être frugal en dimensionnant à sa juste puissance le processeur ! Pour des applications très peu gourmandes, un simple circuit logique peu suffire. Dans votre boîte à outils, vous allez de l'arduino au esp 32 en montant en puissance de calcul [visio_1](https://github.com/arnaudrco/visio/blob/main/Presentation2021-03_visio_1.pdf)

Pour plus de puissance, prendre un processeur avec un jeu réduit d'instruction (RISC reduce instruction set computer) comme le raspberry pi [visio_2](https://github.com/arnaudrco/visio/blob/main/Presentation2021-03_visio_1.pdf)

![image](https://user-images.githubusercontent.com/90700891/191742130-ed52525f-6ff1-4153-ab06-1b7f039b7281.png)

Le module raspberry pico complète notre panoplie avec les [codes](https://github.com/arnaudrco/CROUS-micro-python/tree/main/Python) 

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

Nous utilisons le capteur à ultrason [raspberry-pi-pico-ultrasonic-sensor](https://www.tomshardware.com/how-to/raspberry-pi-pico-ultrasonic-sensor)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/9b02ca85-89b3-4de5-b7a4-82fc2ab6da70)

Le montage

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/8c148dc7-dfc4-4fee-876d-8fba3c97191f)

[code](https://www.freva.com/fr/capteur-de-distance-ultrason-hc-sr04-avec-raspberry-pi-pico/)

     from machine import Pin, time_pulse_us
     import time

     SOUND_SPEED=340 # Vitesse du son dans l'air
     TRIG_PULSE_DURATION_US=10

     trig_pin = Pin(5, Pin.OUT)
     echo_pin = Pin(18, Pin.IN)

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

## tutos

Comment choisir ? J'aime bien les revues comme Elektor [source](https://www.elektormagazine.com/news/introducing-raspberry-pi-rp2040-microcontroller-pico-board)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/0d30d6b6-1ddb-4363-b0e6-050914c4dd66)


1. [installation de l'interface](#installation)
1. [Consoles de jeux](#console)
1. [afficher la température](#affichage)
1. [Créer un périphériques USB sous PICO](#USB)
1. [Développements de code CROUS en micro python](https://github.com/arnaudrco/CROUS-micro-python/wiki)
1. [Développements de code anumby](https://github.com/anumby-source/developpements_raspberry)
1. [développement IA en python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)

L'univers [Arduino](https://github.com/arnaudrco/CROUS-micro-python/wiki/Arduino) est vaste ; découvrez des  [montages](https://github.com/anumby-source/jouets/wiki/Montages) en quelques clics pour faire des [jouets](https://github.com/anumby-source/jouets/wiki) avec des [arduino](https://github.com/arnaudrco/CROUS-micro-python/wiki/Arduino), les nouveaux modules [raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki) ou avec du wifi les petits esp [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki)


* [Math](https://github.com/anumby-source/jouets/wiki/Math)
* [Rust](https://github.com/anumby-source/jouets/wiki/Rust)
* [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
* [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
* [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
* [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
* [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)


* [ Jouets pour petits et grands](https://github.com/anumby-source/jouets/wiki)
* [ Jouets pour petits](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
* [ Jouets arduino](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
* [ Réparation de jouets](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
* [ Réparation de smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
* [ Photovoltaïque](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [ Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [ Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [ Logiciels libres](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
* [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
* [Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
* [Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
* [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
* [Tour PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
* [Installation électrique](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)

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