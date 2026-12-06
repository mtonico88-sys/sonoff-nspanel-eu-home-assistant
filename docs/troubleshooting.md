# Troubleshooting

| Symptom | Ursache / Lösung |
|---------|------------------|
| **Touch tut nichts**, Anzeige stimmt | ESPHome-Integration in Home Assistant: Option „Dem Gerät erlauben, Home-Assistant-Aktionen auszuführen“ einschalten. Siehe [04](04-touch-funktioniert-nicht.md). **Bei uns erlebt, danach dauerhaft behoben.** |
| eWeLink-Add-on bricht ab: `BUILD_FROM should not be blank` | Add-on veraltet, nicht mit der aktuellen Home-Assistant-Version baubar. Entfernen; stattdessen ESPHome und als empfohlenen Weg NSPanel Easy nutzen. Der Add-on-Fehler **bei uns erlebt**; die genaue Firmware auf dem Panel ist nicht bestätigt. |
| Sonoff LAN zeigt nur Relais und Temperatur | Das ist alles, was die Integration liefert. Kein Display-Layout. **Bei uns erlebt.** |
| Alter Geräteeintrag „NSPanel“ ist offline | Rest der eWeLink-Zeit. In Home Assistant entfernen. **Bei uns gesehen.** |
| ESPHome-Log: `Not connected` (nextion) für mehrere Minuten | Beim ersten Start normal (Baudrate wird gesucht). Etwas warten, ggf. Strom aus und an. Upstream: *Panel startup issues*. |
| TFT-Upload startet nicht oder bricht ab | *Display Model* auf **NSPanel EU** stellen, *Update TFT display* drücken, 10–20 Minuten Zeit lassen. Upstream: *TFT upload issues*. |
| Firmware bootet nach dem Seriell-Flash nicht | Prüfen, ob die `.factory.bin` (nicht die einfache `.bin`) geflasht wurde. Upstream. |
| ESP32 geht nicht in den Flash-Modus | IO0 muss beim Einschalten mit GND verbunden sein. TX/RX über Kreuz. Adapter auf 3,3 V. Upstream. |
| Kompilieren stürzt ab | Zu wenig Arbeitsspeicher im ESPHome-Add-on. ESPHome auf dem Rechner nutzen. Upstream. |

Weitere Hilfe: Upstream-Doku <https://edwardtfn.github.io/NSPanel-Easy/> (Troubleshooting-Seiten), GitHub-Issues des Projekts, Home-Assistant-Community.
