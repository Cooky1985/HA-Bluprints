# Heizung: Taster Thermostate zurücksetzen

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fheizung-thermostate-zuruecksetzen%2Fheizung_thermostate_zuruecksetzen.yaml)

Führt beim Drücken eines Tasters die Heizungsautomation einmal aus. Damit werden von Hand geänderte Thermostate wieder auf den vorgesehenen Zustand gesetzt.

- **Datei:** `heizung_thermostate_zuruecksetzen.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Beim Drücken des Tasters wird `automation.trigger` für die Heizungsautomation ausgeführt.
- Deren Bedingungen werden dabei beachtet.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `button` | Taster, der das Zurücksetzen auslöst | – |
| `heating_automation` | Automation, die die Thermostate einstellt | – |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein Taster (`input_button`) und eine Heizungsautomation, die den Zustand selbst ermittelt, z. B. aus [`heizung-anwesenheit-nachtabsenkung`](../heizung-anwesenheit-nachtabsenkung/).

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/heizung_thermostate_zuruecksetzen.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/heizung-thermostate-zuruecksetzen/heizung_thermostate_zuruecksetzen.yaml
```

**Manuell:** `heizung_thermostate_zuruecksetzen.yaml` nach `config/blueprints/automation/user/heizung_thermostate_zuruecksetzen.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/heizung_thermostate_zuruecksetzen.yaml`):

```yaml
alias: 'Heizung: Thermostate zurücksetzen'
use_blueprint:
  path: user/heizung_thermostate_zuruecksetzen.yaml
  input:
    button: input_button.heizung_zuruecksetzen
    heating_automation: automation.heizung_anwesenheit_und_nachtabsenkung
```
