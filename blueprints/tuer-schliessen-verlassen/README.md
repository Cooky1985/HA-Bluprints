# Tür abschließen beim Verlassen

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Ftuer-schliessen-verlassen%2Ftuer_schliessen_verlassen.yaml)

Schließt die Haustür ab, sobald alle gewählten Handys weiter als der eingestellte Abstand vom Zuhause entfernt sind, und meldet es. Wird das Schloss von Hand abgeschlossen und niemand ist in der Nähe, kommt ebenfalls eine Meldung.

- **Datei:** `tuer_schliessen_verlassen.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Ausgelöst wird, wenn ein Handy den Abstand überschreitet oder das Schloss von `unlocked` auf `locked` wechselt.
- Weiter geht es nur, wenn **alle** Entfernungssensoren über dem Abstand liegen. Fällt ein Sensor aus, wird nicht abgeschlossen.
- Dann laufen die `extra_actions`, `lock.lock` und die `push_actions`.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `distance_sensors` | Je Handy ein Sensor mit der Entfernung zum Zuhause in Metern (Integration Näherung) | – |
| `distance` | Ab dieser Entfernung gilt ein Handy als weg | `33` |
| `lock_entity` | Schloss, das abgeschlossen wird | – |
| `extra_actions` | Laufen vor dem Abschließen, z. B. Alarmanlage scharf schalten | leer |
| `title` | Titel der Nachricht | `Haustür abgeschlossen` |
| `message` | Text der Nachricht | `Die Haustür ist abgeschlossen.` |
| `push_actions` | Zum Beispiel eine Push-Nachricht aufs Handy. In Texten stehen die Variablen title und message zur Verfügung | leer |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein Türschloss mit `lock`-Entität und für jedes Handy ein Entfernungssensor aus der Integration *Näherung* (Proximity). Wer ohne Handy zuhause ist, wird nicht erkannt.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/tuer_schliessen_verlassen.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/tuer-schliessen-verlassen/tuer_schliessen_verlassen.yaml
```

**Manuell:** `tuer_schliessen_verlassen.yaml` nach `config/blueprints/automation/user/tuer_schliessen_verlassen.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/tuer_schliessen_verlassen.yaml`):

```yaml
alias: Tür abschließen beim Verlassen
use_blueprint:
  path: user/tuer_schliessen_verlassen.yaml
  input:
    distance_sensors:
      - sensor.home_entfernung_anna
      - sensor.home_entfernung_ben
    lock_entity: lock.haustuer
    push_actions:
      - action: notify.mobile_app_mein_handy
        continue_on_error: true
        data:
          title: '{{ title }}'
          message: '{{ message }}'
```
