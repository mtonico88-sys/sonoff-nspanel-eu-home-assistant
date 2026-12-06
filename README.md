# Sonoff NSPanel EU mit ESPHome in Home Assistant

Deutsche Anleitung und Erfahrungsbericht: ein **Sonoff NSPanel EU** (Wand-Touchpanel mit zwei Relais) von der eWeLink-Cloud-Firmware auf **ESPHome** umstellen, in **Home Assistant** einbinden und die Lichter, Temperatur und den Vorhang auf dem Display anzeigen und per Touch steuern. Plus die Stolperstelle, bei der die Anzeige zwar lief, aber der Touch nichts schaltete.

> Dieses Repo enthält **keine** Panel-Firmware. Der **empfohlene** Weg für Firmware, Display-Layout (TFT) und Home-Assistant-Blueprint ist das Projekt **[NSPanel Easy](https://github.com/edwardtfn/NSPanel-Easy)** von edwardtfn (MIT). Welche Firmware auf *diesem* Panel genau läuft, ist nicht bestätigt. Wir dokumentieren den empfohlenen Weg, ergänzen eine Konfigurationsvorlage und listen Probleme samt Lösung. Credits: [docs/credits.md](docs/credits.md).

## English summary

A German write-up for flashing a **Sonoff NSPanel EU** with **ESPHome** and wiring it into **Home Assistant**. Why: the stock eWeLink firmware only shows eWeLink-cloud devices, and the SonoffLAN integration exposes just the two relays and the temperature, with no layout control. The **recommended** local path (not confirmed as the exact firmware on this panel) is [NSPanel Easy](https://github.com/edwardtfn/NSPanel-Easy): back up (optional), flash ESPHome once over a 3.3 V USB-TTL adapter, upload the Nextion display file, import the NSPanel Easy blueprint, and pick your entities in the UI.
**Field note:** after the flash the panel appeared in Home Assistant and the display showed lights, temperature and the curtain state, but touching a tile did nothing. Home Assistant's log showed rejected commands from the panel. The cause was Home Assistant's ESPHome option **"Allow the device to perform Home Assistant actions"**, which is off by default. Enabling it fixed touch control permanently. The repo includes a config skeleton (no secrets), a troubleshooting guide and a short list of what we could not document. **Mains voltage: only work on the panel with power disconnected; use at your own risk.**

## Warnung

- Das NSPanel hängt an **Netzspannung (230 V)**. Arbeite am geöffneten Gerät **nur stromlos** (Sicherung aus). Wenn du dich unsicher fühlst, lass es einen Elektriker machen.
- Der TTL-Adapter muss auf **3,3 V** stehen. 5 V können das Panel zerstören.
- Der erste Flash löscht die Original-Firmware samt gerätespezifischer Zugangsdaten. Wer zurück will, sichert sie vorher (Upstream-Anleitung „Backing up the stock firmware“).
- Garantie ist danach weg. Alles auf eigene Verantwortung.

## Ergebnis (Stand 6. Dezember 2026, laut Autor)

- Panel läuft mit ESPHome und ist per ESPHome-Integration in Home Assistant.
- Das Display zeigt eingeschaltete Lichter, die Temperatur und ob der Vorhang auf oder zu ist.
- Die Steuerung per Touchdisplay funktioniert (dauerhaft, nachdem die HA-Aktionsfreigabe gesetzt wurde).

## Weg in 7 Schritten

| # | Schritt | Wo |
|---|---------|----|
| 1 | Original-Firmware verstehen und Entscheidung treffen (warum ESPHome) | [docs/01-warum-esphome.md](docs/01-warum-esphome.md) |
| 2 | Material besorgen, Panel öffnen, 3,3-V-TTL anschließen | [docs/02-flashen.md](docs/02-flashen.md) |
| 3 | ESPHome-Gerät anlegen, Konfiguration einfügen, erste Firmware per Kabel | [docs/02-flashen.md](docs/02-flashen.md), [esphome/nspanel.example.yaml](esphome/nspanel.example.yaml) |
| 4 | Panel in Home Assistant hinzufügen | [docs/03-home-assistant.md](docs/03-home-assistant.md) |
| 5 | Display-Datei (TFT) hochladen, Modell *NSPanel EU* wählen | [docs/03-home-assistant.md](docs/03-home-assistant.md) |
| 6 | Blueprint importieren, Lichter, Temperatur, Vorhang auswählen | [docs/03-home-assistant.md](docs/03-home-assistant.md) |
| 7 | **Touch aktivieren:** „Dem Gerät erlauben, Home-Assistant-Aktionen auszuführen“ | [docs/04-touch-funktioniert-nicht.md](docs/04-touch-funktioniert-nicht.md) |

Alle Probleme und Lösungen auf einen Blick: [docs/troubleshooting.md](docs/troubleshooting.md).

## Ordner

```
docs/                       Anleitung, Touch-Problem, Troubleshooting, Credits
esphome/
  nspanel.example.yaml      Konfigurationsvorlage (Platzhalter, keine Secrets)
  secrets.example.yaml      Muster für die ESPHome-secrets.yaml
TODO.md                     Lücken, die noch zu füllen sind
```

## Lizenz

Eigene Texte und Vorlagen: MIT, siehe [LICENSE](LICENSE). NSPanel Easy ist ebenfalls MIT (Copyright Edward Firmo). Die Vorlage in `esphome/` folgt dem Beispiel aus der NSPanel-Easy-Dokumentation. Prüfe vor dem Einsatz immer die aktuelle Version dort. Keine Gewähr.

Kein offizielles Sonoff-, ESPHome-, Home-Assistant- oder NSPanel-Easy-Projekt.
