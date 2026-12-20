# Mückenstecker nachts (feste Zeiten)

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fmueckenstecker-nachts%2Fmueckenstecker_nachts.yaml)

Schaltet einen Mückenstecker (oder einen anderen Schalter) zu festen Uhrzeiten ein und aus.

- **Datei:** `mueckenstecker_nachts.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Zur Einschaltzeit wird `switch.turn_on` ausgeführt, zur Ausschaltzeit `switch.turn_off`.
- Es gibt keine Bedingung. Ein- und ausgeschaltet wird die Zeitsteuerung über den Schalter der Automation.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `switch_target` | Schalter oder Steckdosen, die geschaltet werden | – |
| `on_time` | Uhrzeit zum Einschalten | `19:00:00` |
| `off_time` | Uhrzeit zum Ausschalten | `05:00:00` |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Eine schaltbare Steckdose.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/mueckenstecker_nachts.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/mueckenstecker-nachts/mueckenstecker_nachts.yaml
```

**Manuell:** `mueckenstecker_nachts.yaml` nach `config/blueprints/automation/user/mueckenstecker_nachts.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/mueckenstecker_nachts.yaml`):

```yaml
alias: Mückenstecker nachts
use_blueprint:
  path: user/mueckenstecker_nachts.yaml
  input:
    switch_target:
      entity_id:
        - switch.mueckenstecker
    on_time: '19:00:00'
    off_time: 05:00:00
```
