8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/c58d7210-4ac1-4ed9-b0b3-e529657a02cd)

Venez dans les associations, ne restez pas toujours chez vous ! Souvent je suis resté bloqué sur un projet malgré les multiples tutos sur internet ou les multiples kits commerciaux me proposant des solutions. Avec très peu de moyens matériels, beaucoup d'astuces, des composants du Proto ou des objets de récupération, en discutant au repair café d'Orsay ou à l'Anumby, je découvre la sobriété même dans le numérique !

# led multicolore sur pico pi zero

devinette sur quelle broche est la LED néopixel : pin 16 

<img width="498" height="167" alt="image" src="https://github.com/user-attachments/assets/5593d286-a5c0-4b0c-8d76-a83de81139be" />

[Code](https://github.com/arnaudrco/CROUS-micro-python/blob/main/esp32S3/neo.py) en changeant le numero de broche : 16 

<img width="515" height="155" alt="image" src="https://github.com/user-attachments/assets/75e1f0bd-7438-4c9b-8bf5-b2a4f976c955" />

brochage

<img width="736" height="402" alt="image" src="https://github.com/user-attachments/assets/badc727d-2465-4088-893a-fa96717c7189" />


# changer la couleur avec votre main 

comment faire changer la couleur avec ma main ? j'utilise un détecteur à ultrason ; aucune soudure n'est nécessaire

<img width="718" height="520" alt="image" src="https://github.com/user-attachments/assets/1431cc4e-4e0e-44f5-96c5-7323de9cadc3" />

Le détecteur est installé sur les broches 19 à 21

    echo_pin = Pin(21, Pin.IN)
    trig_pin = Pin(20, Pin.OUT)
    plus = Pin(19, Pin.OUT)

code [ICI](https://github.com/anumby-source/raspberry-pico/blob/main/ultra-son/boot.py)

Vasilisa m'a demandé de faire un mur murmurant : mettre en route un appareil lorsque l'on se rapproche ; le détecteur peut être réglé sur une distance donnée ; le signal est lu sur une broche du pico.


# Consoles de jeux

Les anciens arduinos devaient être programmés ; il a fallu ajouter un écran mais j'ai tout de suite commencé par jouer avec les picos avec un "glisser-coller" d'un fichier : pico est vu comme une clé USB en appuyant sur "boot" en le branchant ; fichiers à recopier pour consoles de jeux [ici](https://github.com/anumby-source/raspberry-pico/tree/main/invader)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/c48238e1-3f19-446d-b485-7c3a14e8dfdc)


# Pico avec l'environnement Arduino

Le Pico est plus récent que l'arduino : il n'a pas encore toutes les librairies ni la facilité d'utilisation ; il est plus rapide avec un double cœur et nous utiliserons un clone muni d'une diode colorée pour réaliser des montages sans soudure à ultrason ou un Big Ben donnant la température ! 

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


# installation du clone dans l'environnement Arduino

Le Pico est utilisable avec l'environnement Arduino [ici](https://www.upesy.fr/blogs/tutorials/install-raspberry-pi-pico-on-arduino-ide-software#) en copiant dans les préférences :

     https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/7c4c7268-168b-4e77-8062-b7bbdf80c5db)

J'installe le gestionnaire des cartes

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/b5ef3a87-fb7e-426c-802e-eefc96ecc6ee)

Et je choisis ma carte

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/ae5f57ec-a7f4-4603-8076-73a0af38b56f)

Il y a beaucoup de choix : le constructeur est VCC-GND RP2040

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/8f4dddc5-60f6-4a1b-a797-87f4ae66b116)



# Linux sur pico

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/4d5ecf8c-65b9-410d-8045-8e43ad65d6d6)

Linux en version minimale avec [fuzix-on-raspberry-pi-pico](https://www.raspberrypi.com/news/how-to-get-started-with-fuzix-on-raspberry-pi-pico/)

# Programme RUST sur pico

Rust : Un langage qui offre à tous le pouvoir de construire des logiciels fiables et efficaces dit le site. Je programme en RUST sur  [pico](https://www.franksworld.com/2022/02/07/rust-runs-on-everything-including-the-raspberry-pi-pico/)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/302d160e-8118-4344-afee-e6c4f0a3ca2b)

Comme dans 2001, l’Odyssée de l’espace : HAL permet de jouer à [rust](https://github.com/anumby-source/jouets/wiki/Rust)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/32487053-fec5-45fc-8cb9-954fb38568f5)


A lire sur le site https://www.repaircafe-orsay.org/reprise-des-activites-dete/

## tutos

### [leçons Raspberry](https://docs.sunfounder.com/projects/umsk-fr/fr/latest/04_pi_pico/pico_lesson01_button.html)

suivez le guide ! Peu d'éléments sur l'utilisation wifi et Bluetooth mais 34 leçons sur les capteurs et quelques afficheurs


<img width="1001" height="565" alt="image" src="https://github.com/user-attachments/assets/04715f27-acd0-4154-8950-9dd7e68f89b4" />


### revues

Comment choisir ? J'aime bien les revues comme Elektor [source](https://www.elektormagazine.com/news/introducing-raspberry-pi-rp2040-microcontroller-pico-board)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/0d30d6b6-1ddb-4363-b0e6-050914c4dd66)


L'univers [Arduino](https://github.com/arnaudrco/CROUS-micro-python/wiki/Arduino) est vaste ; découvrez des  [montages](https://github.com/anumby-source/jouets/wiki/Montages) en quelques clics pour faire des [jouets](https://github.com/anumby-source/jouets/wiki) avec des [arduino](https://github.com/arnaudrco/CROUS-micro-python/wiki/Arduino), les nouveaux modules [raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki) ou avec du wifi les petits esp [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki)


1. [Développements de code CROUS en micro python](https://github.com/arnaudrco/CROUS-micro-python/wiki)
1. [Développements de code anumby](https://github.com/anumby-source/developpements_raspberry)
1. [développement IA en python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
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


[Mots clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

A [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
[Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
[Animations2021](https://github.com/arnaudrco/visio/wiki/Animations-2021)
[Animations2022](https://github.com/arnaudrco/visio/wiki/Animations-2022)
[Animations2023](https://github.com/arnaudrco/visio/wiki/Animations-2023)
[Animations2024](https://github.com/arnaudrco/visio/wiki/Animations-2024)
[Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
B
[Boite à outils](https://github.com/anumby-source/jouets/wiki#%C3%A9tape-1--la-bo%C3%AEte-%C3%A0-outils)
[Boomerang](https://github.com/arnaudrco/exemples/wiki/Boomerang)
C
[Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
[CLIMAT](https://github.com/arnaudrco/visio/wiki/CLIMAT)
[code anumby](https://github.com/anumby-source/developpements_raspberry)
[CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki)
[cymbales électroniques](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
D
[Développements](https://github.com/arnaudrco/visio/wiki/D%C3%A9veloppements)
[Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
E
[électricité](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)
[Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
[Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
[Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
F
[Festisol](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
[Festisol](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
G
[Gometz le Chatel](https://github.com/arnaudrco/visio/wiki/REPAIR-CAFE-%C3%A0-GOMETZ-LE-CHATEL)
[GPIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
I
[Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
[Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
[IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
[jardin solaire](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
J
[Jeux informatiques anciens](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
[Jouets](https://github.com/anumby-source/jouets/wiki)
[Jouets pour petit](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
[Jouets amusants](https://github.com/arnaudrco/exemples/wiki/Jouets-amusants)
L
[Logiciels](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
[Low-Tech](https://github.com/arnaudrco/visio/wiki/Low-Tech)
[LUDOMAT](https://github.com/arnaudrco/visio/wiki/LUDOMAT)
[ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
M
[Machine à café](https://github.com/arnaudrco/exemples/wiki/Machine-%C3%A0-caf%C3%A9)
[Math](https://github.com/anumby-source/jouets/wiki/Math)
[micropython](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/Serveur-Web)
[Mini-Austin-avec-batterie-plomb](https://github.com/arnaudrco/exemples/wiki/Mini-Austin-avec-batterie-plomb)
[Mode-d'emploi](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
[Montages](https://github.com/anumby-source/jouets/wiki/Montages)
N
[nvme](https://github.com/arnaudrco/exemples/wiki/Carte-m%C3%A8re-PC-avec-acc%C3%A9l%C3%A9ration-nvme)
O
[Olympiade](https://github.com/arnaudrco/visio/wiki/OLYMPIADE)
[Organigramme](https://github.com/arnaudrco/visio/wiki/Organigramme)
P
[PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
[Photovoltaïque](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
[Pico W600](https://github.com/arnaudrco/CROUS-micro-python/wiki/Pico-W600)
[Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
[Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)
[python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
R
[Raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki)
[Répéteur WiFi](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
[Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
[Robot tournesol](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
[Robot](https://github.com/arnaudrco/exemples/wiki/robot-%C3%A0-deux-roues-motoris%C3%A9es#odom%C3%A9trie###)
[Rust](https://github.com/anumby-source/jouets/wiki/Rust)
S
[Service Jeunesse](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
[Simulateur](https://github.com/arnaudrco/exemples/wiki/simulateur-de-vol)
[Smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
[Sonnette programmable](https://github.com/anumby-source/jouets/wiki/Sonnette-programmable)
[Status](https://github.com/arnaudrco/visio/blob/main/Statuts%20RCO%20TMP.pdf)
[Stockage](https://github.com/arnaudrco/exemples/wiki/stockage-d'%C3%A9nergie)
T
[télécommande IR pour tractopelle](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
[Télécommandes diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande)
[Tiers Lieu](https://github.com/arnaudrco/visio/wiki/Tiers-Lieu)
[Tournesol](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
[Transmission](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
V
[Video](https://github.com/arnaudrco/visio/wiki/Video)
[Visio](https://github.com/arnaudrco/visio/wiki/Visio)
Z [Zéro déchet](https://github.com/arnaudrco/visio/wiki/D%C3%A9fi-Z%C3%A9ro-D%C3%A9chet)





