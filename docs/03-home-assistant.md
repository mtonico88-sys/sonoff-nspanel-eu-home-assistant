# 3. Home Assistant: Einbinden, Display-Datei, Blueprint

Upstream-Referenz für den **empfohlenen** Weg: <https://edwardtfn.github.io/NSPanel-Easy/> (Seiten *Installation*, *Upload TFT*, *Blueprint*). Welche Firmware und welcher Blueprint auf *diesem* Panel genau laufen, ist nicht bestätigt.

## 3.1 Panel in Home Assistant hinzufügen

Nach dem ersten Start sollte Home Assistant das Panel **automatisch entdecken** (Benachrichtigung bzw. unter *Einstellungen → Geräte & Dienste → ESPHome*). Wenn nicht: *Gerät hinzufügen* und Hostname oder IP des Panels eingeben, dann den Anweisungen folgen. Der Schlüssel muss zu dem aus deiner `secrets.yaml` passen.

Danach gibt es eine Geräteseite mit allen Entitäten des Panels (Temperatur, Relais, Display-Einstellungen, *Display Model*, *Update TFT display* …). Es kann ein bis zwei Minuten dauern, bis alles da ist.

> **Wichtig:** Aktiviere in der ESPHome-Integration für dieses Gerät **„Dem Gerät erlauben, Home-Assistant-Aktionen auszuführen“**. Ohne diese Option zeigt das Panel zwar Zustände an, aber **Berührungen schalten nichts**. Details: [04-touch-funktioniert-nicht.md](04-touch-funktioniert-nicht.md).

## 3.2 Display-Datei (TFT) hochladen

Das Display (Nextion) hat eigenen Speicher und eigene Firmware. Die ESPHome-Firmware lädt die passende TFT-Datei und überträgt sie ans Display.

1. Geräteseite des Panels öffnen, unter *Konfiguration* **Display Model** auf **NSPanel EU** stellen (bei den US-Modellen gibt es andere Einträge).
2. **Update TFT display** drücken. Das Display zeigt einen Fortschrittsbalken. Es kann bis zu einer Minute dauern, bis die Übertragung beginnt.
3. Die Übertragung dauert 10 bis 20 Minuten. Hängt sie danach, Panel stromlos machen und neu starten (Upstream: *TFT upload issues*).

## 3.3 Blueprint importieren und Panel einrichten

1. Beim empfohlenen Weg: Blueprint **NSPanel Easy** importieren (Link in der Upstream-Doku, Datei `nspanel_easy_blueprint.yaml`).
2. *Einstellungen → Automationen & Szenen → Automation erstellen → Blueprint verwenden → NSPanel Easy* (oder den Blueprint, den deine Firmware vorgibt).
3. Das richtige Panel auswählen und die **Entitäten** festlegen. Aus unserem Setup (die Namen sind frei, deine sehen anders aus):
   - **Buttons:** Lichter und Szenen pro Raum (bis zu 32 auf 4 Seiten).
   - **Entitäten/Status:** eingeschaltete Lichter, **Temperatur**, **Vorhang** (`cover`, auf/zu).
4. Speichern. Das Panel folgt Änderungen am Blueprint, ohne neu kompiliert zu werden.

### Vorsicht bei „Alles aus“-Kacheln

Eine Kachel wie „Licht aus“ schaltet **alle** Entitäten, die du ihr zugeordnet hast. Bei uns hätte ein einziger Tipp auch beide Kinderzimmer ausgeschaltet. Prüfe die Zuordnung, **bevor** du die Aktionsfreigabe aktivierst (siehe nächste Seite), und teste zuerst mit **einer einzelnen Lampe**, nicht mit der Sammelkachel.

## 3.4 Alte Geräte aufräumen

Wenn du vorher die Originalfirmware mit Sonoff LAN eingebunden hattest, bleibt der alte Geräteeintrag in Home Assistant als **offline** stehen. Du kannst ihn entfernen, sobald das ESPHome-Gerät läuft.
