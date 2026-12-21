# Lüften: Danke und Schließ-Erinnerung (Fenster geöffnet)

Ergänzung zum Blueprint [Lüftungserinnerung pro Raum](../lueften-raum/).

Öffnest du in einem Raum ein Fenster, sagt Alexa:
**"Küche: Danke, dass du das Fenster geöffnet hast. Bitte schließe es in 10 Minuten wieder."**
Die Ansage kommt gleichzeitig auf allen gewählten Echo-Geräten. Ist das Fenster nach der Lüftungsdauer noch offen, kommt eine zweite Ansage zum Schließen.
Optional erscheint zusätzlich auf Tablets ein Popup mit einem animierten, offenen Fenster, dem Raumnamen und dem Hinweis zum Schließen. Das Popup verschwindet, sobald das Fenster zu ist.
Schließt du es vorher, bleibt es still.

## Bedingungen

- Nur innerhalb der Zeitspanne (Standard 09:00 bis 20:00 Uhr)
- Nur wenn mindestens eine ausgewählte Person zuhause ist
- Nur beim ersten geöffneten Fenster im Raum
- Optional nur, wenn die Luftfeuchtigkeit im Raum über der Schwelle liegt

## Eingaben

| Eingabe | Pflicht | Standard |
|---|---|---|
| Raumname | ja | |
| Fensterkontakt(e) | ja | |
| Alexa-Lautsprecher | nein | keine Ansage |
| Lüftungsdauer | nein | 10 min |
| Ansagen ab / bis | nein | 09:00 / 20:00 |
| Personen | ja | |
| Tablet-Popup (Textfelder, Seite, Browser-IDs, Kiosk-Aktion, Bildschirm-Lichter) | nein | aus |
| Nur bei feuchtem Raum | nein | an |
| Luftfeuchtigkeitssensor, Schwelle | ja / nein | 60 % |

## Voraussetzungen

Alexa Media Player (`notify.alexa_media`). Für das Popup: zwei `input_text`-Helfer, eine Dashboard-Seite mit einer animierten Fenster-Karte (`custom:button-card`), Browser Mod und/oder eine ESPHome-Aktion zum Öffnen einer Adresse. Pro Raum eine eigene Automation anlegen.

[![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Flueften-fenster%2Flueften_fenster.yaml)
