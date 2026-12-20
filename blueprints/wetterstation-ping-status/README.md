# Wetterstation: Ping-Status melden

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fwetterstation-ping-status%2Fwetterstation_ping_status.yaml)

Meldet, wenn ein Gerät eine Zeit lang nicht auf Ping antwortet, und meldet, wenn es danach wieder erreichbar ist.

- **Datei:** `wetterstation_ping_status.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Antwortet das Gerät 30 Sekunden (Standard) nicht, laufen die `push_actions` mit der Ausfallmeldung.
- Antwortet es wieder, laufen sie noch einmal, aber nur wenn der Ausfall mindestens so lange gedauert hat.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `ping_sensor` | Sensor, der die Erreichbarkeit meldet (an = erreichbar) | – |
| `device_name` | Name des Geräts in den Nachrichten | `Wetterstation` |
| `offline_seconds` | So lange muss das Gerät ohne Antwort sein | `30` |
| `push_actions` | Zum Beispiel eine Push-Nachricht aufs Handy. In Texten stehen die Variablen title, message und ereignis (offline oder online) zur Verfügung | leer |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein Sensor für die Erreichbarkeit, z. B. aus der Integration *Ping*.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/wetterstation_ping_status.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/wetterstation-ping-status/wetterstation_ping_status.yaml
```

**Manuell:** `wetterstation_ping_status.yaml` nach `config/blueprints/automation/user/wetterstation_ping_status.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/wetterstation_ping_status.yaml`):

```yaml
alias: 'Wetterstation: Ping-Status'
use_blueprint:
  path: user/wetterstation_ping_status.yaml
  input:
    ping_sensor: binary_sensor.wetterstation_ping
    push_actions:
      - action: notify.mobile_app_mein_handy
        continue_on_error: true
        data:
          title: '{{ title }}'
          message: '{{ message }}'
          data:
            ttl: 0
            priority: high
            tag: wetterstation_{{ ereignis }}
```
