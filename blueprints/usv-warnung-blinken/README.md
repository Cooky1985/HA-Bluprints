# Warnung: Stromausfall an der USV (Blinken)

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fusv-warnung-blinken%2Fusv_warnung_blinken.yaml)

Lässt eine Lampe blinken, wenn die Spannung an einer überwachten Steckdose (z. B. vor der USV) ausfällt oder der Sensor nicht erreichbar ist. Das Blinken endet, sobald die Spannung wieder da ist.

- **Datei:** `usv_warnung_blinken.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Ausgelöst wird, wenn der Sensor `unavailable` oder `unknown` meldet oder die Spannung 10 Sekunden (Standard) unter 10 V liegt.
- Die Lampe blinkt in Blöcken von 5-mal. Nach jedem Block wird geprüft, ob die Spannung wieder über 200 V (Standard) liegt.
- Danach wird die Lampe ausgeschaltet.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `voltage_sensor` | Sensor für die Spannung der Steckdose | – |
| `light` | Lampe oder LED-Streifen, der blinkt. Muss bei Stromausfall weiter versorgt sein | – |
| `low_voltage` | Unter diesem Wert gilt der Strom als ausgefallen | `10` |
| `low_for` | So lange muss die Spannung fehlen | 10 Sekunden |
| `ok_voltage` | Über diesem Wert endet das Blinken | `200` |
| `color` | Farbe beim Blinken | `[255, 0, 0]` (RGB) |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Eine Steckdose mit Spannungsmessung und eine Farblampe. Home Assistant, Netzwerk und Lampe müssen bei Stromausfall weiterlaufen.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/usv_warnung_blinken.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/usv-warnung-blinken/usv_warnung_blinken.yaml
```

**Manuell:** `usv_warnung_blinken.yaml` nach `config/blueprints/automation/user/usv_warnung_blinken.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/usv_warnung_blinken.yaml`):

```yaml
alias: 'Warnung: Stromausfall an der USV'
use_blueprint:
  path: user/usv_warnung_blinken.yaml
  input:
    voltage_sensor: sensor.usv_steckdose_spannung
    light: light.led_streifen
```
