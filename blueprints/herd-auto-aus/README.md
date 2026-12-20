# Herd automatisch aus (Uhrzeit)

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fherd-auto-aus%2Fherd_auto_aus.yaml)

Schaltet den Herd (oder einen anderen Schalter) zu einer festen Uhrzeit aus.

- **Datei:** `herd_auto_aus.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Zur eingestellten Uhrzeit wird `switch.turn_off` ausgeführt.
- Es wird nicht geprüft, ob der Herd gerade benutzt wird.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `switch_target` | Schalter, die ausgeschaltet werden | – |
| `off_time` | Zu dieser Uhrzeit wird ausgeschaltet | `21:00:00` |
| `weekdays` | An diesen Wochentagen ist die Automation aktiv | alle Wochentage |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein Schalter, der für die Leistung des Herds ausgelegt ist (z. B. über ein Schütz vom Elektriker). Das Blueprint ist eine Komfortfunktion und ersetzt keine Herdüberwachung.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/herd_auto_aus.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/herd-auto-aus/herd_auto_aus.yaml
```

**Manuell:** `herd_auto_aus.yaml` nach `config/blueprints/automation/user/herd_auto_aus.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/herd_auto_aus.yaml`):

```yaml
alias: Herd automatisch aus
use_blueprint:
  path: user/herd_auto_aus.yaml
  input:
    switch_target:
      entity_id:
        - switch.herd
    off_time: '21:00:00'
```
