# Steuerung mittels HTTP-GET Befehlen

| HTTP Command | Funktion |
|--------------|----------|
| `http://<ip>/set?level=xx` | AUTOMATIK: fährt zu xx % |
| `http://<ip>/set?direction=up` | MANUELL: Motor "hoch" einschalten |
| `http://<ip>/set?direction=down` | MANUELL: Motor "runter" einschalten |
| `http://<ip>/set?direction=stop` | MANUELL: Motor stoppen |
| `http://<ip>/getState` | ruft den Status ab |
| `http://<ip>/restart` | startet den Sonoff neu |
| `http://<ip>/reboot` | siehe restart |
| `http://<ip>/bootConfigMode` | startet den Sonoff im AP-Mode neu |