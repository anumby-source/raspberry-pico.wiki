8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/c58d7210-4ac1-4ed9-b0b3-e529657a02cd)

# sur carte SD

## environnement arduino C/C++

J'utilise le montage [pico-and-rp2040](https://mischianti.org/2023/01/25/raspberry-pi-pico-and-rp2040-boards-how-to-use-sd-card-5/)

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/3152299a-9231-4427-a443-690d876910f2)

le code que j'ai testé [ici](https://github.com/anumby-source/raspberry-pico/tree/main/Files)

* MISO - pin 16
* MOSI - pin 19
* CS   - pin 17
* SCK  - pin 18

Cette bibliothèque est efficace ; un fichier est créé puis effacé ; ça marche !

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/20bc514d-ed0d-4c65-a522-be8253628102)

## en Python

J'ai choisi le brochage 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/c6f0240f-cb66-4a9a-a444-fc30798d9a20)


    from machine import Pin, SPI
    import os, sdcard

    spi = SPI(0)
    sd = sdcard.SDCard(spi, Pin(28))
    os.mount(sd, '/sd')
    os.chdir('sd')
    os.listdir()
    print(open('readme.txt').read())

Je peux voir un fichier enregistré 

![image](https://github.com/anumby-source/raspberry-pico/assets/90700891/a1ee4e97-174a-4b6c-86b7-3dd9f848561e)


# dans la mémoire interne du pico

Télécharger les outils [LittleFS File System](https://github.com/anumby-source/raspberry-pico/blob/main/tools.zip)

test en cours du stockage de données sur un raspberry pico

Uploading Files to the [LittleFS File System](https://arduino-pico.readthedocs.io/en/latest/fs.html#uploading-files-to-the-littlefs-file-system)

PicoLittleFS is a tool which integrates into the Arduino IDE. It adds a menu item to Tools menu for uploading the contents of sketch data directory into a new LittleFS flash file system.

    Download the tool: https://github.com/earlephilhower/arduino-pico-littlefs-plugin/releases

    In your Arduino sketchbook directory, create tools directory if it doesn’t exist yet.

    Unpack the tool into tools directory (the path will look like <home_dir>/Arduino/tools/PicoLittleFS/tool/picolittlefs.jar) If upgrading, overwrite the existing JAR file with the newer version.

    Restart Arduino IDE.

    Open a sketch (or create a new one and save it).

    Go to sketch directory (choose Sketch > Show Sketch Folder).

    Create a directory named data and any files you want in the file system there.

    Make sure you have selected a board, port, and closed Serial Monitor.

    Double check theSerial Monitor is closed. Uploads will fail if the Serial Monitor has control of the serial port.

    Select Tools > Pico LittleFS Data Upload. This should start uploading the files into the flash file system.


Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)