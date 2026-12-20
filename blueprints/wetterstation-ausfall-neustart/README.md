# Wetterstation: Neustart bei Ausfall

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fwetterstation-ausfall-neustart%2Fwetterstation_ausfall_neustart.yaml)

Schaltet die Steckdose eines Geräts kurz aus und wieder ein, wenn es länger nicht erreichbar ist, und meldet Neustart und Rückkehr.

- **Datei:** `wetterstation_ausfall_neustart.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Antwortet das Gerät 5 Minuten (Standard) nicht und ist die Steckdose an, wird sie 10 Sekunden (Standard) aus- und wieder eingeschaltet. Danach laufen die `push_actions`.
- Pro Ausfall gibt es einen Neustart. Bleibt das Gerät danach weg, wird nicht erneut neu gestartet.
- Ist das Gerät nach einem so langen Ausfall wieder da, laufen die `push_actions` noch einmal.
- Modus `queued` (höchstens 3).

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `ping_sensor` | Sensor, der die Erreichbarkeit meldet (an = erreichbar) | – |
| `plug` | Schalter, der das Gerät mit Strom versorgt | – |
| `device_name` | Name des Geräts in den Nachrichten | `Wetterstation` |
| `offline_minutes` | So lange muss das Gerät ohne Antwort sein | `5` |
| `off_seconds` | So lange bleibt die Steckdose aus | `10` |
| `push_actions` | Zum Beispiel eine Push-Nachricht aufs Handy. In Texten stehen die Variablen title, message und ereignis (offline oder online) zur Verfügung | leer |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein Sensor für die Erreichbarkeit (z. B. aus der Integration *Ping*) und eine schaltbare Steckdose.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/wetterstation_ausfall_neustart.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/wetterstation-ausfall-neustart/wetterstation_ausfall_neustart.yaml
```

**Manuell:** `wetterstation_ausfall_neustart.yaml` nach `config/blueprints/automation/user/wetterstation_ausfall_neustart.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/wetterstation_ausfall_neustart.yaml`):

```yaml
alias: 'Wetterstation: Neustart bei Ausfall'
use_blueprint:
  path: user/wetterstation_ausfall_neustart.yaml
  input:
    ping_sensor: binary_sensor.wetterstation_ping
    plug: switch.wetterstation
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
