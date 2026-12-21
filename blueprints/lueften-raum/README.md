# Lüftungserinnerung pro Raum

Erinnert ans Lüften eines einzelnen Raums, wenn die Luftfeuchtigkeit zu hoch ist
**und Lüften den Raum auch wirklich trockener macht**. Für jeden Raum legst du
eine eigene Automation aus diesem Blueprint an.

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Flueften-raum%2Flueften_raum.yaml)

## Wann wird erinnert?

Eine Erinnerung kommt nur, wenn **alle** Punkte stimmen:

- Die relative Luftfeuchtigkeit im Raum liegt über der Schwelle (Standard 60 %).
- Alle gewählten Fensterkontakte des Raums sind geschlossen. Ist ein Fenster
  schon offen oder gekippt, kommt keine Erinnerung.
- Es ist innerhalb des Zeitfensters (Standard 09:00 bis 20:00 Uhr).
- Mindestens eine der gewählten Personen ist zuhause.
- Die Luft draußen enthält mindestens um den Mindestunterschied (Standard
  1 g/m³) weniger Wasser als die Raumluft.

Ausgelöst wird bei drei Gelegenheiten:

1. Die Luftfeuchtigkeit liegt länger als die Wartezeit (Standard 5 Minuten)
   über der Schwelle.
2. Wiederholung in festem Takt (Standard alle 2 Stunden), solange der Raum
   feucht bleibt.
3. Die Außenluft wird trockener als die Raumluft und bleibt es für die
   Wartezeit (Standard 10 Minuten), der Raum ist aber noch zu feucht.

## Warum absolute statt relative Luftfeuchtigkeit?

Die relative Luftfeuchtigkeit hängt von der Temperatur ab und sagt deshalb
allein nichts darüber, ob Lüften hilft. Beispiel im Winter: Drinnen 21 °C und
60 % entsprechen etwa 11 g Wasser pro m³ Luft. Draußen 3 °C und 94 % sind nur
etwa 5,6 g/m³. Trotz der hohen Prozentzahl draußen trocknet Lüften den Raum
deutlich.

Das Blueprint rechnet deshalb aus Temperatur und relativer Luftfeuchtigkeit
jeweils die absolute Luftfeuchtigkeit in g/m³ aus (Magnus-Formel), innen und
außen. Es erinnert nur, wenn die Außenluft um den Mindestunterschied trockener
ist. Das deckt Regen, Nebel und schwüle Sommertage automatisch mit ab. Bei
fehlenden oder nicht verfügbaren Messwerten wird nicht erinnert.

## Eingaben

| Eingabe | Pflicht | Standard | Beschreibung |
|---|---|---|---|
| Raumname | ja | | Text für Ansage und Nachricht |
| Luftfeuchtigkeitssensor (innen) | ja | | Sensor mit device_class `humidity` |
| Temperatursensor (innen) | ja | | Sensor mit device_class `temperature`, am besten vom selben Gerät |
| Fensterkontakt(e) | ja | | Erinnert nur, wenn alle geschlossen sind |
| Personen | ja | | Mindestens eine muss zuhause sein |
| Außentemperatur | ja | | Sensor mit device_class `temperature`, z. B. Wetterstation |
| Außenluftfeuchtigkeit | ja | | Sensor mit device_class `humidity` |
| Mindestunterschied absolute Luftfeuchtigkeit | nein | 1,0 g/m³ | So viel trockener muss die Außenluft sein |
| Wartezeit bei trockener werdender Außenluft | nein | 10 Minuten | Dann kommt die nachträgliche Erinnerung |
| Alexa-Lautsprecher | nein | leer | Ansage über `notify.alexa_media` |
| Weitere Benachrichtigung | nein | leer | Beliebige Aktionen, z. B. Push |
| Schwelle Luftfeuchtigkeit | nein | 60 % | Relativ, innen |
| Wartezeit Luftfeuchtigkeit | nein | 5 Minuten | |
| Wiederholung | nein | alle 2 Stunden | 1 bis 4 Stunden |
| Erinnerungen ab / bis | nein | 09:00 / 20:00 | Zeitspanne, in der erinnert wird (eigener Abschnitt "Zeitspanne") |

In den Texten der weiteren Benachrichtigung stehen die Variablen `room_name`,
`humidity_sensor` und `ah_diff` (absolute Luftfeuchtigkeit innen minus außen in
g/m³) zur Verfügung.

## Beispiel (YAML)

```yaml
alias: "Lüften: Küche"
use_blueprint:
  path: user/lueften_raum.yaml   # an deinen Ordner anpassen
  input:
    room_name: Küche
    humidity_sensor: sensor.kuche_luftfeuchtigkeit
    indoor_temp_sensor: sensor.kuche_temperatur
    window_sensors:
      - binary_sensor.kuche_fensterkontakt
    persons:
      - person.anna
      - person.ben
    outdoor_temp_sensor: sensor.wetterstation_temperatur
    outdoor_humidity_sensor: sensor.wetterstation_luftfeuchtigkeit
    alexa_speakers:
      - media_player.kuche
    push_actions:
      - action: notify.mobile_app_mein_handy
        data:
          title: "🪟 {{ room_name }} lüften"
          message: "Luftfeuchtigkeit {{ states(humidity_sensor) | round(0) }} %, draußen {{ ah_diff | round(1) }} g/m³ trockener"
```

## Voraussetzungen

- Home Assistant 2024.10 oder neuer
- Für die Ansage: die Integration *Alexa Media Player* (`notify.alexa_media`)
- Pro Raum ein Sensor für Luftfeuchtigkeit und Temperatur sowie Fensterkontakte
- Außen ein Sensor für Temperatur und Luftfeuchtigkeit, etwa von einer
  Wetterstation

## Tablet-Popup (optional)

Bei jeder Erinnerung kann zusätzlich auf Tablets ein Popup mit einem animierten offenen Fenster erscheinen (Abschnitt "Tablet-Popup" in den Eingaben). Die Ansage kommt gleichzeitig auf allen gewählten Echo-Geräten. Die Dashboard-Seite dafür wird mit dem Blueprint [Fenster geöffnet](../lueften-fenster/) genutzt.
