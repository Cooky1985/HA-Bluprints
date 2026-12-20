# Heizung: Anwesenheit + Nachtabsenkung + Sommer/Winter

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fheizung-anwesenheit-nachtabsenkung%2Fheizung_anwesenheit_nachtabsenkung.yaml)

Schaltet Thermostate nach Außentemperatur und Sommerbetrieb ein und aus und wählt die Voreinstellung nach Anwesenheit und Uhrzeit (zuhause, Nacht, abwesend). Von Hand eingestellte Temperaturen bleiben bis zum nächsten Ereignis bestehen.

- **Datei:** `heizung_anwesenheit_nachtabsenkung.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Ausgelöst wird, wenn sich die Anwesenheit oder der Sommerbetrieb ändert, zu Beginn und Ende der Nachtabsenkung und wenn die Außentemperatur eine der beiden Grenzen überschreitet.
- **Aus:** Sommerbetrieb ist an oder es ist wärmer als `off_above`.
- **Abwesend:** Es ist kälter als `heat_below` und niemand ist zuhause.
- **Nacht und Tag:** Es ist kälter als `heat_below` und mindestens eine Person ist zuhause. Die Uhrzeit entscheidet über die Voreinstellung.
- Ist `off_above` höher als `heat_below`, ändert sich dazwischen nichts (Hysterese).
- Modus `restart`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `thermostats` | Thermostate, die gesteuert werden | – |
| `persons` | Geheizt wird normal, wenn mindestens eine dieser Personen zuhause ist | – |
| `outdoor_sensor` | Sensor für die Außentemperatur | – |
| `summer_sensor` | binary_sensor oder input_boolean. Ist er an, bleiben die Thermostate aus | – |
| `off_above` | Über dieser Außentemperatur werden die Thermostate ausgeschaltet | `12,9` |
| `heat_below` | Unter dieser Außentemperatur wird geheizt | `13` |
| `night_start` | Ab dieser Uhrzeit gilt die Voreinstellung für die Nacht | `21:00:00` |
| `night_end` | Ab dieser Uhrzeit gilt wieder die Voreinstellung für zuhause | `04:00:00` |
| `preset_home` | Preset der Thermostate am Tag | `home` |
| `preset_sleep` | Preset der Thermostate in der Nacht | `sleep` |
| `preset_away` | Preset der Thermostate, wenn niemand zuhause ist | `away` |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Thermostate, die die drei Voreinstellungen (Presets) unterstützen, z. B. über *Better Thermostat*. Dazu ein `binary_sensor` oder `input_boolean` für den Sommerbetrieb.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/heizung_anwesenheit_nachtabsenkung.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/heizung-anwesenheit-nachtabsenkung/heizung_anwesenheit_nachtabsenkung.yaml
```

**Manuell:** `heizung_anwesenheit_nachtabsenkung.yaml` nach `config/blueprints/automation/user/heizung_anwesenheit_nachtabsenkung.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/heizung_anwesenheit_nachtabsenkung.yaml`):

```yaml
alias: 'Heizung: Anwesenheit und Nachtabsenkung'
use_blueprint:
  path: user/heizung_anwesenheit_nachtabsenkung.yaml
  input:
    thermostats:
      - climate.wohnzimmer
      - climate.kueche
    persons:
      - person.anna
      - person.ben
    outdoor_sensor: sensor.aussentemperatur
    summer_sensor: binary_sensor.sommerbetrieb
```
