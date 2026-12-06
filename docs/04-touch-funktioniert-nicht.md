# 4. Display zeigt alles, aber der Touch schaltet nichts

## Symptom

Das Panel läuft mit ESPHome, ist in Home Assistant, und das Display zeigt richtig an: eingeschaltete Lichter, Temperatur, Vorhang auf oder zu. Aber:

- Tippen auf eine Kachel schaltet **nichts**,
- das Panel zeigt keine Fehlermeldung.

## Ursache

In der ESPHome-Integration von Home Assistant ist für das Gerät die Option

> **Allow the device to perform Home Assistant actions** (deutsch: *Dem Gerät erlauben, Home-Assistant-Aktionen auszuführen*)

standardmäßig **aus**. Laut Home-Assistant-Doku sind solche Optionen „disabled by default and not required – only set them if specifically needed“ und sollten nur bei vertrauenswürdigen Geräten aktiviert werden. Ein NSPanel muss aber Aktionen wie `light.turn_off` auslösen können. Bei ausgeschalteter Option **lehnt Home Assistant jeden Tipp ab**.

Wie wir es gesehen haben: Im Home-Assistant-Log standen **23 abgelehnte Befehle** vom Panel (ab dem Zeitpunkt, an dem wir es ausprobiert hatten). Der erste abgelehnte Befehl war ein „Licht aus“ für mehrere Räume.

Home-Assistant-Doku zur Option: <https://www.home-assistant.io/integrations/esphome/>

## Lösung

1. Home Assistant → *Einstellungen → Geräte & Dienste → ESPHome*.
2. Beim Panel auf das **Zahnrad** (Optionen) klicken. Wenn die Karte kein Zahnrad hat, unterstützt die Integration für dieses Gerät keine Optionen.
3. **„Dem Gerät erlauben, Home-Assistant-Aktionen auszuführen“** einschalten und **Absenden**.
4. Home Assistant lädt das Panel neu. Bei uns gab es keine Fehler. Der Touch funktionierte danach **dauerhaft** (bestätigt).

## Danach testen

- **Mit einer einzelnen Lampe** testen, nicht mit einer Sammelkachel („Alles aus“). Eine Sammelkachel schaltet **alle** zugeordneten Entitäten.
- Wenn es nicht reagiert: Home-Assistant-Log öffnen und prüfen, ob weiter Aktionen abgelehnt werden, ESPHome-Log des Panels ansehen, Stromausfall des Panels versuchen (Strom trennen und wieder anlegen).

## Sicherheit

Die Option erlaubt dem Gerät, Aktionen in Home Assistant auszulösen. Aktiviere sie nur für Geräte, deren Firmware du selbst kontrollierst, und lass dein Smarthome-Netz nicht offen ins Internet.
