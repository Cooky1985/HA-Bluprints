# Disco-Modus (zufällige Farben)

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fdisco-modus%2Fdisco_modus.yaml)

Wechselt zufällige Farben und Helligkeiten auf den gewählten RGB-Lampen, solange der Disco-Schalter an ist. Danach wird der vorherige Zustand der Lampen wiederhergestellt.

- **Datei:** `disco_modus.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Beim Einschalten des Schalters wird der Zustand aller Lampen als Szene gespeichert.
- Danach bekommt jede Lampe reihum eine zufällige Farbe und 30, 60 oder 100 % Helligkeit, solange der Schalter an ist.
- Nach dem Ausschalten oder nach der maximalen Anzahl Farbwechsel (Standard: 1800, das sind mindestens 30 Minuten) wird der gespeicherte Zustand wiederhergestellt und der Schalter ausgeschaltet.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `disco_switch` | input_boolean, der den Disco-Modus startet und beendet | – |
| `lights` | RGB-Lampen, die mitmachen | – |
| `interval` | Wartezeit nach jedem Farbwechsel aller Lampen | `1` |
| `max_rounds` | Sicherheitsgrenze: Nach so vielen Wechseln endet der Disco-Modus von selbst | `1800` |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein `input_boolean` als Schalter und Lampen, die Farben unterstützen. Achtung: Schnelle Farbwechsel können bei lichtempfindlichen Menschen Anfälle auslösen.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/disco_modus.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/disco-modus/disco_modus.yaml
```

**Manuell:** `disco_modus.yaml` nach `config/blueprints/automation/user/disco_modus.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/disco_modus.yaml`):

```yaml
alias: Disco-Modus
use_blueprint:
  path: user/disco_modus.yaml
  input:
    disco_switch: input_boolean.disco_modus
    lights:
      - light.wohnzimmer
      - light.kueche
```
