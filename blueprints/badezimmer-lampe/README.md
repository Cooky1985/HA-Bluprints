# Badezimmer-Lampe (Präsenz + Helligkeit)

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fbadezimmer-lampe%2Fbadezimmer_lampe.yaml)

Schaltet das Licht bei Anwesenheit ein, wenn die Sonne untergegangen ist oder der Raum zu dunkel ist, und schaltet es ohne Anwesenheit wieder aus. Optional bleibt von Hand eingeschaltetes Licht an, bis es wieder ausgeschaltet wird.

- **Datei:** `badezimmer_lampe.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Wird 1 Sekunde lang Anwesenheit gemeldet, geht das Licht an, wenn die Sonne unter dem Horizont steht oder der Raum dunkler als 100 lx (Standard) ist. Die Helligkeit wird nur beim Einschalten geprüft.
- Ist 30 Sekunden (Standard) niemand da, geht das Licht aus.
- **Absicherung:** Ist die Lampe seit 2 Minuten (Standard) an und niemand da, wird sie ausgeschaltet, z. B. wenn jemand sie von Hand eingeschaltet hat.
- **Manuell (optional, mit `manual_helper`):** Schaltet ein Benutzer das Licht am Dashboard oder in der App ein oder drückt die Ein-Taste am Taster, merkt sich der Helfer das. Das Licht bleibt dann an, auch wenn niemand mehr da ist, und die Absicherung greift nicht. Sobald die Lampe ausgeschaltet wird, übernimmt wieder die Automatik.
- War das Licht schon durch die Automatik an, macht es die Ein-Taste am Taster ebenfalls dauerhaft. Am Dashboard muss es dafür einmal aus- und wieder eingeschaltet werden.
- Für manuelles Licht gibt es keine Zeitbegrenzung.
- Modus `queued`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `presence_sensor` | Sensor, der Anwesenheit im Raum meldet | – |
| `illuminance_sensor` | Sensor für die Helligkeit im Raum | – |
| `light` | Lampe, die geschaltet wird | – |
| `lux_below` | Unter diesem Wert wird auch tagsüber eingeschaltet | `100` |
| `brightness` | Helligkeit der Lampe | `100` |
| `color_temp` | Farbtemperatur der Lampe | `6465` |
| `off_delay` | So lange muss der Raum leer sein, bevor das Licht ausgeht | 30 Sekunden |
| `backup_delay` | Ist die Lampe so lange an und niemand da, wird sie ausgeschaltet | 2 Minuten |
| `manual_helper` | Schalter-Helfer (`input_boolean`) als Merker für manuelles Licht, je Lampe ein eigener | leer (Automatik schaltet immer) |
| `switch_triggers` | Auslöser für die Ein-Taste eines Tasters, wirkt nur mit `manual_helper` | leer |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein Präsenzmelder, ein Helligkeitssensor und eine Lampe mit einstellbarer Farbtemperatur.

Für manuelles Licht zusätzlich ein Helfer vom Typ *Schalter* (*Einstellungen → Geräte & Dienste → Helfer*). Ein Blueprint kann ihn nicht selbst anlegen.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/badezimmer_lampe.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/badezimmer-lampe/badezimmer_lampe.yaml
```

**Manuell:** `badezimmer_lampe.yaml` nach `config/blueprints/automation/user/badezimmer_lampe.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/badezimmer_lampe.yaml`):

```yaml
alias: Badezimmer-Lampe
use_blueprint:
  path: user/badezimmer_lampe.yaml
  input:
    presence_sensor: binary_sensor.badezimmer_praesenz
    illuminance_sensor: sensor.badezimmer_helligkeit
    light: light.badezimmer
```

Mit manuellem Licht und einem Taster, der über den Switch Manager schaltet (`name` ist der Name des Tasters im Switch Manager, `button` die Nummer der Ein-Taste):

```yaml
alias: Badezimmer-Lampe
use_blueprint:
  path: user/badezimmer_lampe.yaml
  input:
    presence_sensor: binary_sensor.badezimmer_praesenz
    illuminance_sensor: sensor.badezimmer_helligkeit
    light: light.badezimmer
    manual_helper: input_boolean.badezimmer_licht_manuell
    switch_triggers:
      - trigger: event
        event_type: switch_manager_action_triggered
        event_data:
          name: Bad Taster
          button: 1
```
