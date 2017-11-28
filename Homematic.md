**Voraussetzungen:** 
  - installiertes CUxD-Addon auf der CCU
  - ein weiteres CUxD Gerät, das wie folgt erstellt wird:
    - Typ = (40) 16 Kanal Universalsteuerung
    - Control = **Jalousie**
    - Name = SonoffDualShutter (oder ein beliebiger anderer Name)  
    - Seriennummer wird automatisch vergeben
    - Geräte-Icon ist beliebig wählbar

 
![cuxddev](https://github.com/jp112sdl/SonoffDualShutterHMLOX/blob/master/Images/ccu2_cuxd_new.png)    
  
Es wird anschließend in der WebUI ein Gerät namens "SonoffDualShutter" mit 16 Kanälen erzeugt.<br>
Somit lassen sich mit einem CUxD Gerät bis zu 16 Sonoff Dual Rollladenaktoren einbinden.

Nun in "Einstellungen" -> "Geräte" den ersten Kanal umbenennen, in den Namen, den man in der Sonoff-Konfiguration als Gerätenamen festgelegt hat (oder festlegen möchte). Hier z.B. "Rollladen Flur". 
![cuxddevname](https://github.com/jp112sdl/SonoffDualShutterHMLOX/blob/master/Images/ccu2_webui_geraete.png)    

Anschließend klickt man auf "Einstellung" des Geräts/1.Kanals "Rollladen Flur.

![cuxddevname](https://github.com/jp112sdl/SonoffDualShutterHMLOX/blob/master/Images/ccu2_webui_geraeteeinstellungen.png)    

`BLIND|CMD_EXEC` aktivieren<br>
`BLIND|CMD_SHORT` = `/usr/local/addons/cuxd/curl -s http://<ip>/set?cuxdlevel~3D$VALUE$`<br>
`BLIND|CMD_LONG` = `/usr/local/addons/cuxd/curl -s http://<ip>/set?cuxdlevel~3D$VALUE$`<br>
`BLIND|CMD_STOP` = `/usr/local/addons/cuxd/curl -s http://<ip>/set?direction~3Dstop`<br>
_`<ip>` ist durch die IP-Adresse des Sonoff Dual zu ersetzen_

<br><br>Unter "Status und Bedienung" -> "Geräte" lässt sich nun der Rollladen steuern.
![cuxddevname](https://github.com/jp112sdl/SonoffDualShutterHMLOX/blob/master/Images/ccu2_webui_geraetebedienung.png)    
