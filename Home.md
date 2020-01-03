
## Windows Treiber

Normalerweise sollte der in Atmelstudio mitgelieferte Treiber ausreichen.
Falls nicht kann der Zadig Treiber installiert werden. Für die serielle Schnittstelle (USB) benötigt man einen FTDI treiber.

* [Atmelstudio 7](https://www.microchip.com/mplab/avr-support/atmel-studio-7)
* [Zadig Treiber installations Tool](https://zadig.akeo.ie/)
* [FTDI für Serialport](https://www.ftdichip.com/Drivers/VCP.htm)

## Hardware

Die Pins des Atmega32 sind am Goldboard4 wie in der folgenden Grafik belegt. PAx, PBx, PCx, und PDx sind die Ports des AVR. ADCx sind die Analogpins der Goldboard lib. Dx sind die Digitalpins der Goldboard lib.
Die Nummern stimmen mit der lib überein.

![](images/Pinbelegung.svg.png)

## software

[Dokumentation](https://teeheee.github.io)