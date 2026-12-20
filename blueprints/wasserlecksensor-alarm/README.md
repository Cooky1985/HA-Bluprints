# Wasserlecksensor-Alarm

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fwasserlecksensor-alarm%2Fwasserlecksensor_alarm.yaml)

Startet bei einem Wasserleck ein Skript (z. B. blinkende Lampen) und Benachrichtigungen. Sobald der Sensor wieder trocken ist, wird das Skript beendet und die Lampe zurückgesetzt.

- **Datei:** `wasserlecksensor_alarm.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Meldet der Sensor Wasser, wird das Skript gestartet. Danach laufen die `push_actions`.
- Wechselt der Sensor von `on` auf `off`, wird das Skript beendet und die Lampe kurz auf weiß gesetzt und ausgeschaltet.
- Für jeden Sensor eine eigene Automation anlegen.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `water_sensor` | Wasserlecksensor (an = nass) | – |
| `alarm_script` | Skript, das bei Wasser startet und bei Trockenheit beendet wird | – |
| `light` | Lampe, die danach weiß gesetzt und ausgeschaltet wird | – |
| `title` | Titel der Nachricht | `Wasseraustritt` |
| `push_actions` | Zum Beispiel eine Push-Nachricht aufs Handy. In Texten stehen die Variablen title und message zur Verfügung | leer |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein Wasserlecksensor, ein Skript für den Alarm und eine Lampe mit einstellbarer Farbtemperatur. Das Beispiel nutzt die Sprachausgabe der Companion-App für Android.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/wasserlecksensor_alarm.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/wasserlecksensor-alarm/wasserlecksensor_alarm.yaml
```

**Manuell:** `wasserlecksensor_alarm.yaml` nach `config/blueprints/automation/user/wasserlecksensor_alarm.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/wasserlecksensor_alarm.yaml`):

```yaml
alias: Wasserlecksensor-Alarm
use_blueprint:
  path: user/wasserlecksensor_alarm.yaml
  input:
    water_sensor: binary_sensor.wassermelder_bad
    alarm_script: script.lampen_blinken
    light: light.kueche
    push_actions:
      - action: notify.mobile_app_mein_handy
        continue_on_error: true
        data:
          title: '{{ title }}'
          message: TTS
          data:
            ttl: 0
            priority: high
            media_stream: alarm_stream_max
            tts_text: '{{ message }}'
```
