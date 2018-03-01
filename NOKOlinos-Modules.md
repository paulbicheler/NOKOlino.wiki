# Modules

NOKOlino benötigt einige Module und elektronische sowie mechanische Teile, die hier einzeln aufgeführt werden. Zunächst werden die Module beschrieben. Auf der nächsten Seite folgt eine Liste aller verwendeten Bauteile.

In order to build NOKOlino certain modules, electronic and mechanical parts are needed. Every module is described in their own section. On the next page a list of all used components can be found.

*Fotos: Nikolai Radke*

### ATtiny  
  
![ATtiny](http://www.nikolairadke.de/NOKOlino/attiny.png)  
  
The ATtiny is a microcontroller from Microchiop (formerly ATMEL) whose bigger cousin is most prominently used in the well known **Arduino-boards**: As the name suggest it is simple to program, robust, has low power requirements and its TINY. This makes is well-suited for creating little monsters and other small projects. To build NOKOlino the **ATtiny85**  (8kb Flash, 512 Bytes RAM, 512 Bytes EEPROM) or the **ATtiny45** (4kb Flash, 256 Bytes RAM, 256 Bytes EEPROM) can be used. The price difference is only a few cents and the overall cost is about **1€**.

The ATtiny can be programmed using the Arduino-IDE which must be configured for this microcontroller. In oder to flash the chip you can following the instructions in this wiki on how to use a real **Arduino-board** (Uno, Nano,...) or you can use a programmer.

Like the rest of this you don't need **any programming knowledge**. Compiling the NOKOlino-Software is explained in a novice-friendly way.

  
### MP3-Modul JQ6500  
  
![JQ6500](http://www.nikolairadke.de/NOKOlino/mp3modul.png) 

Like his big brother NOKO the NOKOlino makes use of a **JQ6500-16p**. Unlike NOKO the 16P version is used here. This means that instead of 28 Pins as in the JQ6500-28p only 16 Pins are available. And instead of an SD-card the modules internal memory is used. **2 MByte or 16 MByte** is not a lot but enough to store NOKOlinos comments in good audio-quality. When purchasing the module you might get one with only **1 MByte or 8 MByte**. Sound samples matching these memory types are provided.
  
**New:** In the meantime modules with **4 MByte or 32 MByte** were sighted in the wild. Despite the differences they cost about the same; thankls to massproduction. Again for these version with more memory an **extended voice-set** is available. It contains 165 sound samples instead of the usual 70. 

If you use Windows then sound files are uploaded through a fany Chinese app (Note: Beware of sarcasm). For Linux users a tool is provided in this github repository. The modul is not very well document but unlike the one used in the bigger brother it has an efficient and working low-energy mode. The cost of these modules is around **2€**.

### Speaker
 
![NOKOlino Speaker](http://www.nikolairadke.de/NOKOlino/lautsprecher.png)

To make NOKOlino get heard a VISATON K20.40 **2W 8Ohm** speaker is used. Despite its small size **20x40x7,5mm** it has a surprisingly deep sound and its small size makes it easy to put into NOKOlino. These can be had for **4,50€**.
  
### Battery
  
![NOKOlino Battery](http://www.nikolairadke.de/NOKOlino/akku.png)  
  
A Lithium-Polymer Battery with 3,7V and 1000mAh is used which should NOKOlino independant of any external powersupply for around **60 hours**. The battery's measurements are 48x30x9mm and it has a circuit to prevent overcharging. The price is around **5,50€**.

Als netzunabhängige Stromversorgung dient ein Lithium-Polymer Akku mit 3,7V und 1000mAh, damit sollte NOKOlino etwa **60 Stunden** ohne Stromnetz überstehen. Der verwendete Akku hat die Maße 48x30x9mm und verfügt über einen Überlastungsschutz. Zu haben ist er ab etwa **5,50€**  
  
### Charging module TP4056-Protect  

![NOKOlino Charging module](http://www.nikolairadke.de/NOKOlino/lademodul2.png)  
This module is used to charge NOKOlino's battery with **5V, 1A**. Contrary to the TP4056 used in the bigger NOKO, this module has discharge protection. The step-up converted is providing similar functionality in NOKO. The prices are similarly low and start at **1€**. If you source it from China then you can get 10 fir 2€. Please make sure that you get one with **6 pins**!
  
  
### Micro-USB-Jack
  
![NOKOlino Charging Jack](http://www.nikolairadke.de/NOKOlino/usb_buchse2.png)  
NOKOlino is charge through this socket module. With its small size it can be sewn into one of the legs and the two mounting holes provid strain-relief. Almost any mobilephone charger with a micro-USB plug can be plugged into it to satisfy its low hunger for energy. Prices start at **1€**
  
The socket also works as a base for the switch to send NOKOlino off to sleep.
  
## Moving on...

These are all the modules that are used. Your usual electronics shop should carry most of them, alternatively check the usual auction-sites.

On the next page you find a list of [all electronic parts](NOKOlinos-BOM)


