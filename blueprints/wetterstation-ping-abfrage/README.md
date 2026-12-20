# Wetterstation Ping: regelmäßige Abfrage

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fwetterstation-ping-abfrage%2Fwetterstation_ping_abfrage.yaml)

Aktualisiert einen Ping-Sensor (oder eine andere abfragbare Entität) in einem festen Abstand.

- **Datei:** `wetterstation_ping_abfrage.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Im eingestellten Abstand wird `homeassistant.update_entity` ausgeführt.
- Läuft eine Abfrage noch, wird die nächste ohne Warnung übersprungen.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `entity` | Entität, die aktualisiert wird | – |
| `interval` | Wie oft abgefragt wird | `/1` |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Eine Entität, die sich abfragen lässt, z. B. aus der Integration *Ping*. Damit die Integration nicht zusätzlich selbst abfragt, in ihren Systemoptionen das Abfragen von Änderungen ausschalten.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/wetterstation_ping_abfrage.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/wetterstation-ping-abfrage/wetterstation_ping_abfrage.yaml
```

**Manuell:** `wetterstation_ping_abfrage.yaml` nach `config/blueprints/automation/user/wetterstation_ping_abfrage.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/wetterstation_ping_abfrage.yaml`):

```yaml
alias: 'Wetterstation Ping: Abfrage'
use_blueprint:
  path: user/wetterstation_ping_abfrage.yaml
  input:
    entity: binary_sensor.wetterstation_ping
    interval: /1
```
