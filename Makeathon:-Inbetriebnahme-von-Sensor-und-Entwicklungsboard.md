# Inbetriebnahme des Sensors „LIS3DH“ mit dem Entwicklungsboard „Feather M0 Adalogger“
Zur Inbetriebnahme des Sensors „LIS3DH“ mit dem Entwicklungsboard „Feather M0 Adalogger“ ist die Arduino IDE empfehlenswert. Hier gibt es bereits vom Board- bzw. Sensor-Hersteller Adafruid verschiedene Bibliotheken und vorprogrammierte Beispiele. Im Folgenden wird detailliert erläutert wie mit der Arduino IDE und dem Entwicklungsboard „Feather M0 Adalogger“ der „LIS3DH“ Sensor in Betrieb genommen werden kann.

## Installation und Einrichtung der Arduino IDE
Für das Board wird die Arduino IDE-Version 1.6.4 oder höhe benötigt, welche auf der [Arduino-Homepage](https://www.arduino.cc/en/Main/Software) kostenlos zum Download angeboten wird. Nach der Installation sind verschiedene Einstellungen vorzunehmen, um das Entwicklungsboard „Feather M0 Adalogger“ in die IDE zu implementieren. Über die Menüleiste **Datei/Voreinstellungen** können die Voreinstellungsoptionen geöffnet werden.


![Board_in_IDE_einfuegen](https://cloud.githubusercontent.com/assets/28532329/26297568/b75d81f0-3ed3-11e7-80a6-0cbff3460336.jpg)

Die verwendeten Einstellungen sind in der nachfolgenden Abbildung ersichtlich. Das Hinzufügen der Adafruit-Entwicklungsboards wird durch das einfügen der URL „https://adafruit.github.io/arduino-board-index/package_adafruit_index.json“ im Punkt „Zusätzliche Boardverwalter-URLs“ ermöglicht. [[Quelle](https://learn.adafruit.com/adafruit-feather-m0-adalogger/setup)]

![voreinstellungen_arduino_ide](https://cloud.githubusercontent.com/assets/28532329/26297571/b765598e-3ed3-11e7-9306-086fbad9086d.jpg)

Unter **Werkzeuge/Board->Boardverwaltung** lassen sich nun die verschiedenen Adafruid-Boards in die IDE implementieren.


![arduino_ide_board_install](https://cloud.githubusercontent.com/assets/28532329/26297569/b760a4c0-3ed3-11e7-9e44-4460d9a3a80f.jpg)


Dazu sind die „Arduino SAMD Boards“ und die „Adafruit SAMD Boards“ zu installiert. Nach der Installation ist über **Werkzeuge/Board** das Entwicklungsboard „Adafruit Feather M0“ auszuwählen. [[Quelle](https://learn.adafruit.com/adafruit-feather-m0-adalogger/using-with-arduino-ide)]

## Treiber Installation
Die [Board-Treiber](https://github.com/adafruit/Adafruit_Windows_Drivers/releases/download/1.2/adafruit_drivers.exe) sind herunter zu laden und am PC zu installieren. Im Anschluss, nachdem das Board mittels USB mit dem PC verbunden wurde, wird dieses selbständig installiert und dem Board ein entsprechender COM-Port zugewiesen, welche in der IDE unter **Werkzeuge/Port->COM#** zur Kommunikation mit dem Board auszuwählen ist. Die Schnittstelle ist dabei nur verfügbar bei angeschlossenem Entwicklungsboard. [[Quelle](https://learn.adafruit.com/adafruit-feather-m0-adalogger/using-with-arduino-ide)]


## Leichter Einstig mit Programmierbeispiele
Es gibt bereits verschiedene Programmierbeispiele die den Umgang von Board und Sensor vereinfachen. Diese sind unter folgenden Links zu finden:
* https://github.com/cavemoa/Feather-M0-Adalogger
* https://github.com/adafruit/Adafruit_LIS3DH

Für dessen Nutzung sind die Bibliotheken [Adafruit_LIS3DH](https://github.com/adafruit/Adafruit_LIS3DH), [RTZero](https://github.com/arduino-libraries/RTCZero) und [Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor) in die Arduino IDE einzubinden.


### Einbinden von Bibliotheken in die Arduino IDE
Über die Menüleiste unter **Sketch/Bibliothek einbinden->.ZIP-Bibliothek hinzufügen…** können die heruntergeladenen Bibliotheken in Form einer Zip-Datei direkt eingebunden werden. 


![arduino_ide_lib_einbinden](https://cloud.githubusercontent.com/assets/28532329/26297570/b7625662-3ed3-11e7-8666-6f0aaf79c0a0.jpg)

Es gilt zu beachten, dass Änderungen in den Bibliotheken vorgenommen wurden und daraus eine Anpassung zur Implementierung der USB-Schnittstelle in den Programmierbeispiele notwendig ist. Falls die Änderung noch nicht in den Beispielen vorgenommen wurde, ist „#define Serial SerialUSB“ durch „#define Serial Serial“ zu ersetzen. [[Quelle](https://forums.adafruit.com/viewtopic.php?f=22&t=88793)]



### Einrichten einer I²C-Verbindung zum LIS3DH-Sensor
Das „Feather M0 Adalogger“ nutzt die Pins SCL (Pin-Nummer: 21) und SDA (Pin-Nummer: 20) für die Schnittstelle. Diese sind mit den gleichnamigen Pins des LIS3DH-Sensors elektrisch zu kontaktieren:
* Feather M0: SCL (21) -> LIS3DH: SCL
* Feather M0: SDA (20) -> LIS3DH: SDA

Mit einem der Programmierbeispiele wie z.B. **…/Adafruit_LIS3DH-master/examples/acceldemo.ino** kann so, durch einfache Anpassung der Pin-Belegung im Programm-Code, der Sensor ausgelesen werden. Des Weiteren ist darauf zu achten, dass „#define Serial SerialUSB“ durch „#define Serial Serial“ ersetzt und „Adafruit_LIS3DH lis“ nach der verwendeten Schnittstelle ausgewählt wurde.


### Einrichten einer SPI-Verbindung zum LIS3DH-Sensor
Um eine SPI-Verbindung aufzubauen sind folgende Pins elektrisch leitend miteinander zu verbinden:
* Feather M0: MISO (22) -> LIS3DH: SCL
* Feather M0: MOSI (23) -> LIS3DH: SDA
* Feather M0: SCK (24) -> LIS3DH: SDO
* Feather M0: 5 (5) -> LIS3DH: CS

Als Chip-Select (CS) kann dabei ein beliebiger I/O-Pin des Entwicklungsboard verwendet werden. Bei Verwendung von Programmierbeispielen sind entsprechend die Pin-Belegungen anzupassen. Des Weiteren ist darauf zu achten, dass „#define Serial SerialUSB“ durch „#define Serial Serial“ ersetzt und „Adafruit_LIS3DH lis“ nach der verwendeten Schnittstelle ausgewählt wurde. Ein bereits angepasstes Code-Beispiel findet sich [hier](https://github.com/Fraunhofer-LBF/OpenAdaptronik/blob/master/accel_SC.ino).
