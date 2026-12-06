# 1. Warum ESPHome? Unsere Entscheidung

## Ausgangslage

Das **Sonoff NSPanel EU** kommt mit Firmware, die über die **eWeLink-Cloud** läuft. Im Original kannst du:

- die beiden Relais an der Unterseite per Taste schalten,
- die interne Temperatur anzeigen,
- Geräte aus **deinem eWeLink-Konto** auf dem Display ablegen (App: Widgets).

Nicht möglich: Geräte außerhalb von eWeLink (bei uns zum Beispiel Zigbee-Lampen in Home Assistant), eigenes Layout, Betrieb ohne Cloud.

## Was wir zuerst probiert haben

1. **Sonoff LAN** (Integration von AlexxIT über HACS): läuft lokal und bringt die zwei Relais, Temperatur und weitere Sensoren als Entitäten in Home Assistant. Ein Layout fürs Display lässt sich damit **nicht** einstellen.
2. **Altes eWeLink-Add-on / Repository in Home Assistant:** Der Build brach mit `BUILD_FROM should not be blank` ab. Das Add-on war veraltet und ließ sich mit der aktuellen Home-Assistant-Version nicht mehr bauen. Wir haben das kaputte Repository wieder entfernt.

## Ergebnis der Recherche

Ohne das Add-on gibt es zwei Wege:

- **Original-Firmware:** Layout nur in der eWeLink-App (Widgets), und dort nur eWeLink-Geräte, keine Lampen aus Home Assistant.
- **ESPHome, empfohlener Weg [NSPanel Easy](https://github.com/edwardtfn/NSPanel-Easy):** Layout über einen Blueprint in Home Assistant (bis zu 32 Buttons und 32 Entitäten, vier Seiten pro Art), komplett lokal. Dafür muss das Panel **einmal geöffnet und per USB-TTL-Adapter geflasht** werden. Danach laufen Updates per WLAN (OTA). Welche Firmware auf *diesem* Panel genau läuft, ist nicht bestätigt.

Wir haben uns für ESPHome entschieden. Der Preis dafür: Gerät öffnen, 3,3-V-TTL-Adapter (ca. 5 bis 10 €), etwa 15 Minuten.

> Hinweis zum Projektstand: NSPanel Easy ist die Fortführung von `Blackymas/NSPanel_HA_Blueprint` durch denselben Hauptentwickler. Das alte Repo bekommt laut Ankündigung nur noch kritische Fixes. Wer heute neu anfängt, nimmt als empfohlenen Weg NSPanel Easy.
