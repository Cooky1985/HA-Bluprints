# Tablet-Browser automatisch neu starten

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Ftablet-browser-neustart%2Ftablet_browser_neustart.yaml)

Drückt zu festen Uhrzeiten und nach dem Start von Home Assistant den Taster, der den Browser eines Wand-Tablets neu startet.

- **Datei:** `tablet_browser_neustart.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Zu jeder eingestellten Uhrzeit wird `button.press` ausgeführt.
- Ist `on_ha_start` an, passiert das auch nach jedem Start von Home Assistant.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `restart_button` | Taster, der den Browser neu startet | – |
| `times` | Zu diesen Uhrzeiten wird neu gestartet, im Format HH:MM:SS | `01:00:00`, `04:30:00`, `18:00:00` |
| `on_ha_start` | Auch nach dem Start von Home Assistant neu starten | an |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein Tablet mit einem Taster zum Neustart des Browsers, z. B. über die Integration *Fully Kiosk Browser*.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/tablet_browser_neustart.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/tablet-browser-neustart/tablet_browser_neustart.yaml
```

**Manuell:** `tablet_browser_neustart.yaml` nach `config/blueprints/automation/user/tablet_browser_neustart.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/tablet_browser_neustart.yaml`):

```yaml
alias: Tablet-Browser neu starten
use_blueprint:
  path: user/tablet_browser_neustart.yaml
  input:
    restart_button: button.tablet_browser_neu_starten
    times:
      - 04:30:00
      - '18:00:00'
```
