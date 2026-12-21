# Sirene: Alarm-Benachrichtigung

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fsirene-benachrichtigung%2Fsirene_benachrichtigung.yaml)

Führt bei jedem neuen Alarm Benachrichtigungs-Aktionen aus. Für Rauch, Einbruch und Wasser lassen sich eigene, laute Aktionen festlegen, für Sabotage und weitere Kontakte normale.

- **Datei:** `sirene_benachrichtigung.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Ausgelöst wird, wenn ein Melder von `off` auf `on` wechselt oder die Alarmanlage `triggered` erreicht. Jeder neue Alarm gibt eine Nachricht.
- Die Kühlschranktür meldet erst, wenn sie die Wartezeit durchgehend offen war, und dann einmal.
- `title` enthält die Art des Alarms (z. B. „Rauchalarm“), `message` den Namen des Melders und die Uhrzeit.
- Bei Rauch, Einbruch und Wasser laufen die `loud_actions`, sonst die `normal_actions`.
- Modus `queued` (höchstens 10).

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `alarm_panel` | Alarmanlage, z. B. Alarmo | – |
| `smoke_sensors` | Rauchmelder (an = Alarm) | leer |
| `water_sensors` | Wasserlecksensoren (an = Wasser) | leer |
| `tamper_sensors` | Sabotagekontakte, z. B. der Sirene (an = Sabotage) | leer |
| `contact_sensors` | Weitere Kontakte, z. B. ein Serverschrank (an = geöffnet) | leer |
| `fridge_sensors` | Türkontakte, die erst nach der Wartezeit melden (an = geöffnet) | leer |
| `fridge_delay` | So lange muss die Kühlschranktür offen sein, in Sekunden | `30` |
| `fridge_title` | Titel der Nachricht für die Kühlschranktür | `Kühlschrank offen` |
| `contact_title` | Titel der Nachricht für die weiteren Kontakte | `Kontakt geöffnet` |
| `loud_actions` | Zum Beispiel eine laute Push-Nachricht. Verfügbar sind die Variablen title und message | leer |
| `normal_actions` | Zum Beispiel eine normale Push-Nachricht. Verfügbar sind die Variablen title und message | leer |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Eine Alarmanlage in Home Assistant und die Companion-App auf dem Handy. Der Kanal `alarm_stream` im Beispiel klingelt auf Android auch bei lautlosem Handy.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/sirene_benachrichtigung.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/sirene-benachrichtigung/sirene_benachrichtigung.yaml
```

**Manuell:** `sirene_benachrichtigung.yaml` nach `config/blueprints/automation/user/sirene_benachrichtigung.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/sirene_benachrichtigung.yaml`):

```yaml
alias: 'Sirene: Benachrichtigung'
use_blueprint:
  path: user/sirene_benachrichtigung.yaml
  input:
    alarm_panel: alarm_control_panel.alarmo
    smoke_sensors:
      - binary_sensor.rauchmelder_flur
    water_sensors:
      - binary_sensor.wassermelder_bad
    loud_actions:
      - action: notify.mobile_app_mein_handy
        data:
          title: 🚨 {{ title }}
          message: '{{ message }}'
          data:
            channel: alarm_stream
            ttl: 0
            priority: high
    normal_actions:
      - action: notify.mobile_app_mein_handy
        data:
          title: '{{ title }}'
          message: '{{ message }}'
```
