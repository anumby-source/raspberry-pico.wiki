8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/c58d7210-4ac1-4ed9-b0b3-e529657a02cd)

# Circuit Python

Un micro logiciel spécifique [ici](https://circuitpython.org/board/vcc_gnd_yd_rp2040/)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/fdd359fe-48cf-4f40-b137-d3c1c0d98310)

Le fonctionnement sous circuitpython est très différent au démarrage que micropython ; circuitpython a certains avantages pour les  composants  vendus par Adafruit [ici](https://andywarburton.co.uk/2023/i-asked-chatgpt-which-is-better-circuitpython-or-micropython/). 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/d96bb334-e6a0-4dbe-a2fa-f4f9c7ddeaa0)

## lecteur MP3 avec circuitpython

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

# interface Mu

L'interface Mu que je recommande pour circuitpython donne accès directement aux fichiers avec une bonne console de communication nommée REPL (Read Eval Print Loop )

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/b5231c18-6b7a-4133-8f9c-cfe065d7565e)

![Mu](https://github.com/anumby-source/raspberry-pico/assets/90700891/fd8a2f0e-325d-4e98-a91e-9821beed57b6)

Il n'y a pas de bouton "stop" sur Mu : j'utilise le bouton REPL qui lance la console comme pour un arduino. 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/75021dd2-87a3-4b8c-be0c-95691ac0f806)

Thonny a un bouton stop moins efficace. Nous allons voir d'autres interfaces logicielles CROUS

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/4cb7a05a-1cb6-4a99-a775-5761aac2f35c)

# conclusion personnelle

Je ne recommande pas circuitpython pour débuter : 

* le fonctionnement sous circuitpython est trop différent au démarrage que micropython plus universel
* circuitpython ne prend pas en compte les clones non produits par le vendeur 
* l'interpréteur est lourd et la mémoire restante est très faible : moins de 3 Mo pour les fichiers MP3 dans le lecteur 