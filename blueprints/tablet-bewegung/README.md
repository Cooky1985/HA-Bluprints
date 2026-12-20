# Tablet-Bildschirm nach Anwesenheit

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Ftablet-bewegung%2Ftablet_bewegung.yaml)

Schaltet den Bildschirm eines Wand-Tablets bei Anwesenheit ein und ohne Anwesenheit aus.

- **Datei:** `tablet_bewegung.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Bei Anwesenheit geht der Bildschirm an und der Bildschirmschoner aus.
- Ist niemand mehr da, gehen Bildschirmschoner und Bildschirm aus.
- **Nachlauf:** Wurde der Bildschirm von etwas anderem eingeschaltet (z. B. einem Klingel-Pop-up) und ist niemand da, geht er nach 2 Minuten (Standard) wieder aus.
- Modus `restart`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `presence_sensor` | Sensor, der Anwesenheit im Raum meldet | – |
| `screen_switch` | Schalter für den Bildschirm des Tablets | – |
| `screensaver_switch` | Schalter für den Bildschirmschoner des Tablets | – |
| `follow_up` | Ist der Bildschirm so lange an und niemand da, geht er wieder aus | 2 Minuten |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein Präsenzmelder und ein Tablet mit schaltbarem Bildschirm, z. B. über die Integration *Fully Kiosk Browser*.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/tablet_bewegung.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/tablet-bewegung/tablet_bewegung.yaml
```

**Manuell:** `tablet_bewegung.yaml` nach `config/blueprints/automation/user/tablet_bewegung.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/tablet_bewegung.yaml`):

```yaml
alias: Tablet-Bildschirm nach Anwesenheit
use_blueprint:
  path: user/tablet_bewegung.yaml
  input:
    presence_sensor: binary_sensor.kueche_praesenz
    screen_switch: switch.tablet_bildschirm
    screensaver_switch: switch.tablet_bildschirmschoner
```
