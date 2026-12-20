# Nachtlicht mit Abschaltzeit

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fnachtlicht%2Fnachtlicht.yaml)

Schaltet ein Nachtlicht mit geringer Helligkeit ein und nach der eingestellten Zeit sanft wieder aus.

- **Datei:** `nachtlicht.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Nach dem Start geht das Licht mit 1 % Helligkeit (Standard) an.
- Nach 30 Minuten (Standard) wird es über 5 Sekunden ausgeblendet.
- Ohne Auslöser startet die Automation nur über `automation.trigger`, z. B. mit einer Dashboard-Schaltfläche.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `light` | Licht, das als Nachtlicht dient | – |
| `brightness` | Helligkeit des Nachtlichts | `1` |
| `duration` | Nach dieser Zeit geht das Licht aus | 30 Minuten |
| `transition` | So lange dauert das Ausblenden | `5` |
| `start_triggers` | Optional: Auslöser für den Start. Ohne Auslöser lässt sich die Automation von Hand, per Dashboard oder aus anderen Automationen starten | leer |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein dimmbares Licht.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/nachtlicht.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/nachtlicht/nachtlicht.yaml
```

**Manuell:** `nachtlicht.yaml` nach `config/blueprints/automation/user/nachtlicht.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/nachtlicht.yaml`):

```yaml
alias: Nachtlicht
use_blueprint:
  path: user/nachtlicht.yaml
  input:
    light: light.nachtlicht
    duration:
      minutes: 30
    start_triggers:
      - trigger: time
        at: '19:30:00'
```
