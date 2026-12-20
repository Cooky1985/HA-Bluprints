# Laden Fahrrad (nach Leistung)

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fladen-fahrrad%2Fladen_fahrrad.yaml)

Schaltet Ladegeräte ein, sobald ein Leistungssensor länger über einem Grenzwert liegt, und wieder aus, wenn die Leistung darunter fällt.

- **Datei:** `laden_fahrrad.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Liegt die Leistung 5 Minuten über 100 W (Standard), wird `switch.turn_on` ausgeführt.
- Liegt sie 2 Minuten unter 99 W (Standard), wird `switch.turn_off` ausgeführt.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `power_sensor` | Sensor, dessen Leistung entscheidet | – |
| `charger_target` | Schalter der Ladegeräte | – |
| `on_above` | Über dieser Leistung wird eingeschaltet | `100` |
| `on_for` | So lange muss die Leistung darüber liegen | 5 Minuten |
| `off_below` | Unter dieser Leistung wird ausgeschaltet | `99` |
| `off_for` | So lange muss die Leistung darunter liegen | 2 Minuten |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein Sensor mit der Geräteklasse `power` und schaltbare Steckdosen für die Ladegeräte.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/laden_fahrrad.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/laden-fahrrad/laden_fahrrad.yaml
```

**Manuell:** `laden_fahrrad.yaml` nach `config/blueprints/automation/user/laden_fahrrad.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/laden_fahrrad.yaml`):

```yaml
alias: Laden Fahrrad
use_blueprint:
  path: user/laden_fahrrad.yaml
  input:
    power_sensor: sensor.leistung
    charger_target:
      entity_id:
        - switch.ladegeraete
```
