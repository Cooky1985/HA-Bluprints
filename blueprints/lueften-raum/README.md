# Lüftungserinnerung pro Raum (Luftfeuchtigkeit + Wetter)

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Flueften-raum%2Flueften_raum.yaml)

Erinnert ans Lüften eines einzelnen Raums, wenn die Luftfeuchtigkeit zu hoch und das Fenster zu ist. Erinnert wird nur im eingestellten Zeitfenster, nur wenn jemand zuhause ist und nicht, solange es draußen regnet. Für jeden Raum eine eigene Automation anlegen.

- **Datei:** `lueften_raum.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- **Auslöser Feuchtigkeit:** Die Luftfeuchtigkeit liegt für die Wartezeit (Standard: 5 Minuten) über der Schwelle.
- **Auslöser Wiederholung:** Zur vollen Stunde (Standard: alle 2 Stunden), solange es feucht bleibt. Gezählt wird ab Mitternacht, bei „Alle 2 Stunden“ also 10:00, 12:00, 14:00 Uhr usw.
- **Auslöser Regenende:** Keine der ausgeschlossenen Wetterlagen herrscht mehr, und das für die Wartezeit (Standard: 10 Minuten).
- **Bedingungen:** Erinnert wird nur im Zeitfenster (genau zur Endzeit nicht mehr), wenn mindestens eine der gewählten Personen zuhause ist, die Luftfeuchtigkeit über der Schwelle liegt, alle Fensterkontakte `off` (geschlossen) melden und draußen keine der ausgeschlossenen Wetterlagen herrscht.
- **Benachrichtigung:** Zuerst laufen die Aktionen aus `push_actions`, danach kommt über `notify.alexa_media` die Ansage „Bitte jetzt … lüften.“. Ist kein Lautsprecher gewählt, entfällt die Ansage.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `room_name` | Raumname für Ansagen und Nachrichten | – |
| `humidity_sensor` | Luftfeuchtigkeitssensor im Raum | – |
| `window_sensors` | Fensterkontakte, die alle geschlossen sein müssen | – |
| `persons` | Personen, von denen mindestens eine zuhause sein muss | – |
| `weather_entity` | Wetter-Entität für draußen | – |
| `bad_weather_states` | Wetterlagen, bei denen nicht erinnert wird | `rainy`, `pouring`, `lightning-rainy`, `snowy-rainy`, `hail` |
| `rain_over_wait` | Wartezeit nach Regenende | 10 Minuten |
| `alexa_speakers` | Echo-Geräte für die Ansage, leer = keine Ansage | leer |
| `push_actions` | Weitere Aktionen, z. B. Push-Nachricht | leer |
| `humidity_threshold` | Schwelle der Luftfeuchtigkeit in % | `60` |
| `humidity_wait` | So lange muss der Wert über der Schwelle liegen | 5 Minuten |
| `repeat_hours` | Wiederholung: `/1`, `/2`, `/3` oder `/4` (Stunden) | `/2` |
| `start_time` | Beginn des Zeitfensters | `10:00:00` |
| `end_time` | Ende des Zeitfensters | `20:00:00` |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

In den Texten von `push_actions` stehen die Variablen `room_name` und `humidity_sensor` zur Verfügung, z. B. `{{ states(humidity_sensor) }}`.

## Voraussetzungen

- Ein Luftfeuchtigkeitssensor (Geräteklasse `humidity`) und mindestens ein Fensterkontakt im Raum.
- Eine `weather`-Entität und für jede Person eine `person`-Entität mit Standorterkennung (z. B. Companion-App).
- Für die Ansage die Integration *Alexa Media Player* (stellt `notify.alexa_media` bereit). Ohne sie `alexa_speakers` leer lassen.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/lueften_raum.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/lueften-raum/lueften_raum.yaml
```

**Manuell:** `lueften_raum.yaml` nach `config/blueprints/automation/user/lueften_raum.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/lueften_raum.yaml`):

```yaml
alias: "Lüften: Küche"
use_blueprint:
  path: user/lueften_raum.yaml
  input:
    room_name: Küche
    humidity_sensor: sensor.kueche_luftfeuchtigkeit
    window_sensors:
      - binary_sensor.kueche_fenster
    persons:
      - person.anna
      - person.ben
    weather_entity: weather.zuhause
    alexa_speakers:
      - media_player.kueche
    push_actions:
      - action: notify.mobile_app_handy_anna
        continue_on_error: true
        data:
          title: "{{ room_name }} lüften"
          message: "Luftfeuchtigkeit {{ states(humidity_sensor) | round(0) }} % – bitte {{ room_name }} lüften."
```
