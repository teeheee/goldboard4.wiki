## Visual Studio Code mit Platform-IO Plugin

### Projekt erstellen

Um ein neues Projekt zu erstellen muss das VSC_Template heruntergeladen werden und an dem bevorzugten Speicherort extrahiert werden. Es bietet sich an das Template Archiv für später zwischen zu speichern.
Um dem Projekt einen Namen zu geben muss lediglich der Ordnername geändert werden.

Das Projekt kann dann entweder über das Platformio Plugin mit "Open Project" geöffnet werden oder mittels Visual Studio Code über "open folder".

Achtung! Wenn das Project einem Workspace hinzugefügt wird, funktioniert das lint tool nicht mehr.

### Projekt verwenden

In dem Ordner src findet ihr die main.cpp.
Zusätzliche .c und .h Dateien kommen ebenfalls in diesen Ordner.
Compilieren und übertragen könnt ihr mit den Icons in der unteren blauen Leiste.
Shortcuts:

* strg-alt-b -> compilieren
* strg-alt-u -> programmieren
* strg-alt-s -> serial monitor

Der Programmer kann über platformio.ini ausgewählt werden. Dazu müssen die jeweiligen Zeilen auskommentiert werden (# ist das kommentar zeichen für .ini Dateien).
Mehr informationen dazu findet ihr in der platformio.ini

### Fuses und Bootloader übertragen

Um die Fuses und den Bootloader übertagen zu können muss in platformio.ini ein Programmer ausgewählt werden der keinen Bootloader benötigt.
Also entweder stk500 oder avrispmkii.

> pio run -t bootloader

Es werden nun automatisch die richtigen Fuses und der Bootloader übertragen.
Nach dem Übertragen des Bootloaders sollte die Led am Goldboard blinken.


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
  2. weniger Daten mit SERIAL_PRINTLN ausgeben. Zb mittels delay in der while(true).
  3. SERIAL_BLOCKER in config.h auskommentieren


### Installation des Platform-IO Plugin

Vorraussetzung für die folgenden Schritte ist eine erfolgreiche Installation von Visual Studio Code.
Das Plugin wird über den internen Plugin Manager installiert. Eine Internetverbindung ist nötig.

![](images/vsc/1.png)
![](images/vsc/2.png)
![](images/vsc/3.png)
Wichtig! Warte bis die Installation erfolgreich abgeschlossen ist. Je nach Internetverbindung kann es einige Minuten dauern.
![](images/vsc/4.png)
![](images/vsc/5.png)