<strong>Welcome on this site dedicated to the ''SVXLink Card''</strong>

![Logo](http://svx.f5uii.net/lib/exe/fetch.php?cache=&media=wiki:300px-logo_svxlinkcard_hd.gif)

This project is in developement by 
* Juan F8ASB [http://www.f8asb.com f8asb.com]
* Christian F5UII [http://www.f5uii.net f5uii.net]
* Eugene W4EAE [http://eighmy.com/ eighmy.com]

was initiated by Juan, during a public presentation of the amateur radio repeater in Vosges, F1ZBV [http://www.ra88.org/radio-club-f8khp/rencontre-f1zbvf1zbu-le-17-mai-2015/ the 17th may of 2015].


= Presentation =
This electronic board will be installed over a Raspberry Pi CPU card (Version 2, or version B+). It will be in interface with 
* a radio transmiter/receiver (Link)
* a radio transmiter (TX)
* a radio receiver (RX)

[[File:SVXlink_Card.png|border|800px|The functions of the ''SVXLink Card'']]

==Main functions==
==Main functions==
* Repeater logic based on a Raspberry Pi board and [http://www.svxlink.org/ SVXLink software] 
** Status light indicateurs (Squelch, PTT)
** Isolated audio interfaces with adjustable levels, for the 3 channels
** Powered by an external source between 9 and 12 Volts

==Secondary and optional functions==
* 4 relay switches 400Vac / 4 kVA, with light indicators
* 4 optocoupled inputs states
* 4 opto-coupled analog inputs, adjustable (with divider bridges)
* (or) 2 analog inputs measuring RSSI (received signal level)
* Ambient temperature of the board
* Protection against unexpected shutdowns (restart watchdog)
* Availability of the [https://en.wikipedia.org/wiki/1-Wire 1-Wire] bus (2 connections)
* Availability of the SPI interface ([https://en.wikipedia.org/wiki/Serial_Peripheral_Interface Serial Peripheral Interface])
* Availability of the [https://en.wikipedia.org/wiki/I2C I2C] bus (2 connections)
* Availability of the [https://en.wikipedia.org/wiki/RS-232 RS-232] bus
* Availability of the 4 Raspberry Pi GPIO remaining channels

=Repeater functions=
The software installed  and used is [http://www.svxlink.org/ SvxLink] also developed by an amateur radio (callsign is [http://www.svxlink.org/ SM0SVX]). The software provides a nice number of functions. The SvxLink Card operates these functions. The configuration is SvxLink amended and supplemented to allow for the use of secondary functions of the card:
* Remotely switching power relay (radio way is secured by a DTMF secured rotating code)
* Giving in clear language the radio signal level to the users of the repeater
* Voice announcements of local measures
** Temperature of the board
** Analog measure 
** Status of digital inputs

= To start =

* [[Carte électronique, composants et montage|Electronic card and assembly components]]
* [[Configuration logicielle]]
* [[Essais des interfaces]]
* [[Présentation du cœur logiciel SVXLink]]
* [[Fonctions d'interface]]

= And you, why not reach our team ? =
The project is on the way, under development. We are ready to welcome you in the team, inasmuch that you can contribute to one of the listed topics.
* Electronic
** theoretical competency
** Practising of the soldering iron for testing
* Documentation
** Write user manuals (electronic assembly, software testing, use)
** Traductions
*Programming
** Linux system competency (Raspberry Pi)
** languages met
*** Python
*** Linux shell 
*** TCL
*** Apache / MySql / Php

If you are interested, leave a message directly on the [http://blog.f8asb.com/?page_id=111 contact page of Juan, F8ASB]
