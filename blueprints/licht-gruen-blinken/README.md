# Licht mehrmals grün blinken lassen

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Flicht-gruen-blinken%2Flicht_gruen_blinken.yaml)

Lässt eine Lampe mehrmals in einer Farbe blinken, setzt sie danach auf weiß zurück und schaltet sie aus.

- **Datei:** `licht_gruen_blinken.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Die Lampe geht im Wechsel 1 Sekunde in der gewählten Farbe an und 1 Sekunde aus.
- Danach wird sie kurz weiß eingeschaltet, damit beim nächsten Einschalten nicht die Signalfarbe erscheint, und ausgeschaltet.
- Ohne Auslöser startet die Automation nur über `automation.trigger`, z. B. aus einer anderen Automation.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `light` | Lampe, die blinkt | – |
| `color` | Farbe beim Blinken | `[0, 128, 0]` (RGB) |
| `blink_count` | So oft blinkt die Lampe | `5` |
| `color_temp` | Farbtemperatur, auf die die Lampe zurückgesetzt wird | `2703` |
| `start_triggers` | Optional: Auslöser für den Start. Ohne Auslöser lässt sich die Automation von Hand, per Dashboard oder aus anderen Automationen starten | leer |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Eine Lampe, die Farben und Farbtemperatur unterstützt.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/licht_gruen_blinken.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/licht-gruen-blinken/licht_gruen_blinken.yaml
```

**Manuell:** `licht_gruen_blinken.yaml` nach `config/blueprints/automation/user/licht_gruen_blinken.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/licht_gruen_blinken.yaml`):

```yaml
alias: Licht grün blinken lassen
use_blueprint:
  path: user/licht_gruen_blinken.yaml
  input:
    light: light.kueche
    blink_count: 5
```
