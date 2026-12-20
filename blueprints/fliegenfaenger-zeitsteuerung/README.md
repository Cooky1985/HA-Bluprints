# Fliegenfänger Zeitsteuerung (Sonnenuntergang)

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Ffliegenfaenger-zeitsteuerung%2Ffliegenfaenger_zeitsteuerung.yaml)

Schaltet einen Fliegenfänger (oder einen anderen Schalter) bei Sonnenuntergang ein und zu einer festen Uhrzeit wieder aus. Eingeschaltet wird nur, wenn die Sonne nach der frühesten Einschaltzeit untergeht.

- **Datei:** `fliegenfaenger_zeitsteuerung.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Bei Sonnenuntergang wird `switch.turn_on` ausgeführt, wenn es zwischen der frühesten Einschaltzeit und der Ausschaltzeit ist.
- Geht die Sonne früher unter (im Winter möglich), bleibt der Schalter an diesem Tag aus.
- Zur Ausschaltzeit wird `switch.turn_off` ausgeführt.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `switch_target` | Schalter oder Steckdosen, die geschaltet werden | – |
| `earliest_time` | Geht die Sonne vor dieser Uhrzeit unter, wird an dem Tag nicht eingeschaltet | `16:00:00` |
| `off_time` | Uhrzeit zum Ausschalten | `00:00:00` |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

In Home Assistant muss der Standort eingestellt sein, damit der Sonnenuntergang stimmt.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/fliegenfaenger_zeitsteuerung.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/fliegenfaenger-zeitsteuerung/fliegenfaenger_zeitsteuerung.yaml
```

**Manuell:** `fliegenfaenger_zeitsteuerung.yaml` nach `config/blueprints/automation/user/fliegenfaenger_zeitsteuerung.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/fliegenfaenger_zeitsteuerung.yaml`):

```yaml
alias: Fliegenfänger Zeitsteuerung
use_blueprint:
  path: user/fliegenfaenger_zeitsteuerung.yaml
  input:
    switch_target:
      entity_id:
        - switch.fliegenfaenger
    earliest_time: '16:00:00'
    off_time: 00:00:00
```
