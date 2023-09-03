

Uploading Files to the LittleFS File System[](https://arduino-pico.readthedocs.io/en/latest/fs.html#uploading-files-to-the-littlefs-file-system)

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