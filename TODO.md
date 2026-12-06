# TODO (offene Punkte)

Diese Punkte sind in den vorliegenden Quellen nicht belegt. Vor der Veröffentlichung klären oder als ungeprüft kennzeichnen.

- [ ] **Welches Firmware-Projekt läuft wirklich?** NSPanel Easy ist der empfohlene Weg und passt zum Ergebnis (Display mit Lichtern, Temperatur, Vorhang, Steuerung über Blueprint). Ein ausdrücklicher Beleg (YAML, Screenshot, Version) fehlt. Alternativen wie das Vorgängerprojekt `NSPanel_HA_Blueprint` oder Tasmota/Lovelace-UI sind nicht ausgeschlossen.
- [ ] **Flash-Ablauf:** Welcher USB-TTL-Adapter (Chip, 3,3 V bestätigt?), welche Verdrahtung, welches Werkzeug, an welchem Rechner, an welchem Datum? Wurde die Original-Firmware vorher gesichert?
- [ ] **ESPHome- und NSPanel-Easy-Version** (bzw. Blueprint-Version) festhalten und in der Anleitung nennen.
- [x] **Touch-Fix:** Der Haken „Dem Gerät erlauben, Home-Assistant-Aktionen auszuführen“ hat den Touch **dauerhaft** behoben (bestätigt).
- [ ] **Welche Entitäten** liegen auf dem Panel (ohne Klarnamen von Räumen oder Personen in einem öffentlichen Repo, falls das stört: durch Platzhalter ersetzen)? Welche Kacheln außer Licht, Temperatur und Vorhang?
- [ ] **Fotos** (Platine, Verdrahtung, Display-Start, Fortschritt des TFT-Uploads) ohne identifizierende Netzwerkinformationen ergänzen.
- [ ] Die Beispiel-YAML gegen die dann aktuelle NSPanel-Easy-Dokumentation prüfen.
- [x] **Copyright** in `LICENSE`: mtonico88-sys (kein Klarname).
