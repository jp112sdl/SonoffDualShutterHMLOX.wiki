# Nutzung ohne HM oder LOX Anbindung

Möchte man die Level-Logik ohne HomeMatic/Loxone nutzen (bspw. Steuerung über [HTTP-Steuerkommandos](HTTP-Commands) oder der Weboberfläche), so ist in der [(Erst-)Konfiguration WLAN](SonoffDual_Konfiguration) bei
<br>`IP der CCU2` die IP Adresse `0.0.0.0` einzutragen und als 
<br>`Backend`: `HomeMatic` auszuwählen. 
<br>Dies verhindert, dass versucht wird, die Leveländerungen an die CCU zu senden.