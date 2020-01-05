## Atom mit Platform-IO Plugin

Vorraussetzung für die folgenden Schritte ist eine erfolgreiche installation der Atom-IDE.
Da Atom genau wie Visual Studio Code auf Platfrom IO aufbaut kann das selbe template verwendet werden.

### Installation des Platform-IO Plugin

Das Plugin wird über den internen plugin manager installiert. Eine internetverbindung ist nötig.
![](images/platformio/install_1.png)
![](images/platformio/install_2.png)
![](images/platformio/install_3.png)
Die installation von Clang ist optional.
![](images/platformio/install_4.png)


### Projekt erstellen

Um ein neues Projekt zu erstellen muss das VSC_Template heruntergeladen werden und an dem bevorzugten Speicherort extrahiert werden. Es bietet sich an das Template Archiv für später zwischen zu speichern.
Mit dem Menüpunkt Add Projekt Folder kann der Ordner geöffnet werden.
![](images/platformio/usage_1.png)
Die main.cpp findet ihr im src Ordner. Mit dem Haken am linken Rand könnt ihr Compilieren. Der Pfeil ist fürs übertragen. Der Stecker links unten ist für den Seriel Monitor.
![](images/platformio/usage_2.png)
Damit der Serialmonitor funktioniert muss die Baudrate 115200 eingestellt werden.
![](images/platformio/usage_3.png)

### Fuses und Bootloader übertragen

Um die Fuses und den Bootloader übertagen zu können muss in platformio.ini ein Programmer ausgewählt werden der keinen Bootloader benötigt.
Also entweder stk500 oder avrispmkii.

![](images/platformio/bootloader_fuses_3.png)
Nun könnt ihr links unten über das Terminal Symbol eine Konsole öffnen und folgende Befehle eingeben.

> pio run -t bootloader

Es werden nun automatisch die richtigen Fuses und der Bootloader übertragen.
Beim übertragen des Bootloaders sollte die Led am Goldboard blinken.


### Andere Befehle

Eine kurze Übersicht über alle Befehle:

Bootloader und fuses übertragen:
> pio run -t bootloader

Programm compilieren
> pio run

Programm übertragen:
> pio run -t upload

### Problemlösungen

#### Problem: Übertragen mit dem avrispmkii geht nicht.

  > avrdude done.  Thank you.
  > *** Error 1

Lösung:

  1. Lade zadig-x.x.exe von https://zadig.akeo.ie/ herunter
  2. Öffne das Programm und aktiviere "List All Devices" unter "Options"
  3. installiere libusb-win32 für den avrispmkii
  4. merk dir, dass du den Treiber wieder zurückstellen musst, wenn du Atmel Studio mit dem avrispmkii verwenden willst.


#### Problem: Übertragen vom Programm mit dem Bootloader (arduino) hängt.

  > irngendwas mit timeout

Lösung:

  1. reset Knopf drücken
  2. weniger Daten mit SERIAL_PRINTLN ausgeben (delay(1000)!!!)
  3. SERIAL_BLOCKER in config.h auskommentieren
