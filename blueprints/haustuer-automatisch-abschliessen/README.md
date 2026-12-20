# Haustür automatisch abschließen (Uhrzeit)

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fhaustuer-automatisch-abschliessen%2Fhaustuer_automatisch_abschliessen.yaml)

Schließt ein smartes Türschloss zu einer festen Uhrzeit ab, wenn es zu diesem Zeitpunkt noch aufgeschlossen ist.

- **Datei:** `haustuer_automatisch_abschliessen.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Zur eingestellten Uhrzeit wird geprüft, ob das Schloss `unlocked` meldet.
- Ist es aufgeschlossen, wird `lock.lock` ausgeführt. Sonst passiert nichts.
- Ob die Tür tatsächlich geschlossen ist, prüft das Blueprint nicht.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `lock_entity` | Schloss, das abgeschlossen wird | – |
| `lock_time` | Zu dieser Uhrzeit wird geprüft und abgeschlossen | `21:00:00` |
| `weekdays` | An diesen Wochentagen ist die Automation aktiv | alle Wochentage |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein Türschloss mit `lock`-Entität.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/haustuer_automatisch_abschliessen.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/haustuer-automatisch-abschliessen/haustuer_automatisch_abschliessen.yaml
```

**Manuell:** `haustuer_automatisch_abschliessen.yaml` nach `config/blueprints/automation/user/haustuer_automatisch_abschliessen.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/haustuer_automatisch_abschliessen.yaml`):

```yaml
alias: Haustür automatisch abschließen
use_blueprint:
  path: user/haustuer_automatisch_abschliessen.yaml
  input:
    lock_entity: lock.haustuer
    lock_time: '21:00:00'
```
