# Willkommen im SonoffDualShutterHMLOX Wiki!

![Sonoff Product Picture](http://sonoff.itead.cc/images/dual2.jpg)

## Die Idee

Auch wenn die HomeMatic-Geräte (Rollladen-Aktoren [Link](https://www.elv.de/homematic-funk-rollladenaktor-1fach-unterputzmontage.html)) im Vergleich zu Geräten anderer Smarthome-Hersteller recht preiswert sind, kann die Ausstattung des eigenen zu Hauses schnell sehr teuer werden, wenn man eine große Anzahl Rollläden automatisieren möchte.

Die Firma [Itead](https://www.itead.cc) bietet zu einem unschlagbar günstigen Preis (zum Teil unter 9,- EUR pro Stück!) einen Dual-Schaltaktor an, der sich übers WLAN steuern lässt. Um ihn als Rollladenaktor verwenden zu können, habe ich eine eigene Firmware geschrieben.

Da ich auch vom Loxone-Smarthomesystem begeistert bin, ist auch die Unterstützung dieses Systems in die Firmware mit eingeflossen.

Folgende Funktionen ([Link](https://github.com/jp112sdl/SonoffHMLOX/wiki/Funktionsübersicht)) stehen zur Verfügung.

### ACHTUNG: Es gibt keinen Interlock. Das heißt: Sollte ein Relais für eine Richtung mal "kleben"/festhängen und es wird die Gegenrichtung ausgelöst, sind beide Ausgänge spannungsführend, was den Rollladenmotor zerstören kann! Um dies zu verhindern empfiehlt sich der Einsatz eines Trennrelais [[Link]](https://www.jalousiescout.de/Rolladensteuerung/Trennrelais/Jarolift-Trennrelais-TDR2C.html?gclid=EAIaIQobChMI1abh5Zyw2QIVrp3tCh3N9wQHEAQYASABEgLqEfD_BwE). 

Unterstützung weiterer Modelle:
- eine Firmware für den Sonoff Switch / S20 / Touch / SV / POW gibts [hier](https://github.com/jp112sdl/SonoffHMLOX) 
- eine Firmware für den Sonoff Dual / HVIO (als Schalt-Aktor) gibts [hier](https://github.com/jp112sdl/SonoffDualHVIOHMLOX) 