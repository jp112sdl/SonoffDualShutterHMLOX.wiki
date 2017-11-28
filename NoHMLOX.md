# Nutzung ohne HM oder LOX Anbindung

### Möchte man die Level-Logik ohne HomeMatic/Loxone nutzen (bspw. Steuerung über [HTTP-Steuerkommandos](HTTP-Commands) oder der Weboberfläche), so ist in der Erst-Konfiguration bei `CCU2 IP` die IP Adresse `0.0.0.0` einzutragen und als `Backend`: `HomeMatic` auszuwählen. Dies verhindert, dass versucht wird, den aktuellen Level an die CCU zu senden.