# 2. Flashen mit ESPHome (empfohlener Weg: NSPanel Easy)

Dieser Abschnitt folgt der **aktuellen Upstream-Anleitung von NSPanel Easy** als empfohlenem Weg: <https://edwardtfn.github.io/NSPanel-Easy/> (Seite *Installation*). Dort stehen Fotos der Platine und die aktuelle Konfiguration. Welche Firmware auf *diesem* Panel genau läuft, ist nicht bestätigt. Dieses Dokument ist die Kurzfassung mit unseren Hinweisen. Wo wir selbst etwas gemacht haben, steht „bei uns“. Alles andere ist Upstream-Wissen.

> **Sicherheit.** Panel **nur stromlos** öffnen und anschließen (Sicherung aus, Netzspannung nie anliegen lassen). TTL-Adapter auf **3,3 V**. Du bist selbst für deine Sicherheit verantwortlich.

## Material

- USB-TTL-Adapter mit **3,3 V** (zum Beispiel mit CP2102- oder FT232-Chip), umschaltbar auf 3,3 V.
- 4 bis 5 Dupont-Kabel (Steckbrücken), optional Stiftleiste oder Klemmen.
- Kleiner Kreuzschlitz-Schraubendreher.
- Rechner mit **Chrome oder Edge** (für [ESPHome Web](https://web.esphome.io/), Web Serial).
- Home Assistant mit **ESPHome-Add-on** oder ESPHome auf dem eigenen Rechner. Beim Kompilieren braucht ESPHome Arbeitsspeicher (Upstream empfiehlt 4 GB für das Add-on).

## Vorbereiten (vor dem Öffnen!)

Reihenfolge laut Upstream: erst die Konfiguration vorbereiten, dann flashen, sonst flasht man zweimal.

1. In ESPHome (Dashboard) **neues Gerät** anlegen, Typ **ESP32**, Installation **überspringen**.
2. Den **API-Verschlüsselungsschlüssel** (`key:`) in deine `secrets.yaml` übernehmen (Muster: [`esphome/secrets.example.yaml`](../esphome/secrets.example.yaml)).
3. Den Inhalt der Konfiguration durch [`esphome/nspanel.example.yaml`](../esphome/nspanel.example.yaml) ersetzen und Namen anpassen.
4. **Speichern**, dann *Install → Manual download* wählen und die **`.factory.bin`** herunterladen (nicht die einfache `.bin`, die ist für OTA und bootet beim Seriell-Flash nicht). Der erste Build dauert einige Minuten.

## Original-Firmware sichern (optional)

Der erste Flash löscht die Original-Firmware samt gerätespezifischer Zugangsdaten. Wer später zurück will, sichert sie vorher (Upstream: *Backing up the stock firmware*). Wir hatten das als Option eingeplant. **TODO:** ob es tatsächlich gemacht wurde, ist nicht belegt.

## Panel öffnen und anschließen

Panel von der Wand nehmen (Strom aus), hinten aufschrauben. Die Kontakte zwischen Frontteil und Rückteil sind empfindlich.

Verdrahtung (laut Upstream-Anleitung):

| Panel-Platine | USB-TTL-Adapter |
|---------------|-----------------|
| `3V3` | `3V3` / `VCC` (auf 3,3 V gestellt) |
| `TX` | `RX` (über Kreuz!) |
| `RX` | `TX` (über Kreuz!) |
| `GND` | `GND` |
| `IO0` | `GND` (Flash-Modus: **vor** dem Einstecken verbinden) |

Zur Sicherheit vor Kurzschlüssen: Platine nicht auf dem Metall der Display-Rückseite ablegen.

## Flashen

1. Adapter an den Rechner. IO0 ist mit GND verbunden, damit startet der ESP32 im Flash-Modus.
2. In Chrome: <https://web.esphome.io/> → *Connect* → den Seriell-Port des Adapters wählen → die **`.factory.bin`** installieren. Dauert etwa 2 Minuten.
3. Adapter abziehen, **IO0-Verbindung trennen**, Panel zusammenbauen, an die Wand, Strom an.

## Erster Start

Nach dem ersten Booten zeigt das ESPHome-Log mehrere Minuten lang `[W][nextion:…]: Not connected`. Das ist laut Upstream normal (die neue Firmware sucht die UART-Geschwindigkeit des Displays). Danach startet bei `upload_tft_automatically: true` der Upload der Display-Datei (10 bis 20 Minuten, siehe [03-home-assistant.md](03-home-assistant.md)).

## Spätere Updates

Ab jetzt reicht in ESPHome *Install → Wirelessly*. Kein Adapter mehr nötig.

## Bei uns

- Das Panel war später am Strom und in Home Assistant als ESPHome-Gerät eingebunden. Der genaue Flash-Ablauf (Adapter, Verdrahtung, Firmware-Version, Datum) ist in den vorliegenden Quellen **nicht dokumentiert**. Siehe [TODO.md](../TODO.md).
