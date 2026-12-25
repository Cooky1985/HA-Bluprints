# Lüften Erinnerung (Erinnerung, Danke und Schließ-Erinnerung)

Alles rund ums Lüften eines Raums in einem Blueprint (ersetzt die früheren Blueprints `lueften-raum` und `lueften-fenster`). Für jeden Raum eine eigene Automation anlegen. Home Assistant nennt die Automation zunächst wie den Blueprint ("Lüften Erinnerung"); beim Anlegen bitte den Raum im Namen ergänzen, z. B. "Lüften Erinnerung Küche".

[![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Flueften%2Flueften.yaml)

## Ablauf

1. **Erinnerung**: Ist die relative Luftfeuchtigkeit im Raum über der Schwelle, sind alle Fenster zu und ist die Luft draußen (absolute Luftfeuchtigkeit in g/m³, aus Temperatur und relativer Feuchte berechnet) mindestens um den Mindestunterschied trockener, kommt eine Ansage auf den gewählten Alexa-Geräten (gleichzeitig), optional Push-Nachrichten und ein Tablet-Popup mit animiertem offenem Fenster.
2. **Danke**: Wird ein Fenster geöffnet, bedankt sich Alexa, sagt die Lüftungsdauer an (Standard 10 Minuten) und das Tablet-Popup zeigt "Fenster offen" mit einem Countdown (Timer-Helfer) bis zum Schließen.
3. **Schließ-Erinnerung**: Ist das Fenster nach der Lüftungsdauer noch offen, kommt eine Ansage und das Popup erscheint erneut. Beim Schließen wird alles wieder freigegeben.

Alles nur im eingestellten Zeitfenster (Standard 9–20 Uhr) und nur, wenn mindestens eine der gewählten Personen zuhause ist.

## Eingaben

- **Raum**: Raumname, Luftfeuchtigkeits- und Temperatursensor innen, Fensterkontakt(e)
- **Zeitspanne**: von/bis
- **Danke und Schließ-Erinnerung**: Lüftungsdauer, "nur bei feuchtem Raum danken"
- **Anwesenheit und Außenluft**: Personen, Außentemperatur, Außenluftfeuchtigkeit, Mindestunterschied, Wartezeit
- **Benachrichtigung (Hauptschalter, Standard an)**: Alexa-Lautsprecher, weitere Aktionen (z. B. Push)
- **Tablet-Popup (optional, Hauptschalter "Tablet-Popup verwenden")**: Textfelder (`input_text`), Dashboard-Seite, Browser-Mod-Tablets, Kiosk-Tablets (ESPHome-Aktionen), Display-Schalter, Taste "Zurück zum Dashboard", ein Timer-Helfer pro Raum für den Countdown, optional die Liste aller Fensterkontakte
- **Einstellungen**: Schwelle, Wartezeit, Mindestabstand zwischen Erinnerungen (Standard 90 Minuten), Wiederholung

## Hinweise

- Modus `restart`: Öffnet sich während der Erinnerung ein Fenster, wird die Erinnerung beendet und der Danke-Ablauf übernimmt.
- Eine neue Erinnerung wird nicht ausgelöst, solange dieselbe Automation noch läuft.
- Voraussetzungen: die offizielle Integration *Alexa Devices* (als Lautsprecher die Durchsagen-Entitäten `notify.…` wählen), für das Popup Browser Mod und/oder ein Tablet mit ESPHome-Aktionen, dazu ein Dashboard mit der Fenster-Seite.
