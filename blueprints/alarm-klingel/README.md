# Alarm-Klingel (Lampen blinken)

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Falarm-klingel%2Falarm_klingel.yaml)

Lässt beim Klingeln an der Tür die gewählten Lampen mehrmals blinken und stellt danach ihren vorherigen Zustand wieder her.

- **Datei:** `alarm_klingel.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Ausgelöst wird, wenn die Klingel-Entität ein neues Ereignis meldet. Kommt die Klingel nur aus `unavailable` zurück, passiert nichts.
- Vor dem Blinken wird der Zustand aller Lampen als Szene gespeichert, danach wird er wiederhergestellt.
- `lights_delayed` ist für Lampen gedacht, die schneller reagieren als die anderen (z. B. Matter neben einer Cloud-Lampe).
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `doorbell` | Ereignis-Entität der Klingel (Domain event), die nur das Klingeln meldet | – |
| `lights` | Lampen, die sofort geschaltet werden | – |
| `lights_delayed` | Optional: schneller reagierende Lampen, die um den Versatz später geschaltet werden, damit alle gleichzeitig blinken | leer |
| `delay_ms` | Versatz in Millisekunden. Er bestimmt auch das Blinktempo | `640` |
| `color` | Farbe beim Blinken | `[255, 0, 0]` (RGB) |
| `blink_count` | So oft blinken die Lampen | `5` |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Eine Klingel mit `event`-Entität (z. B. Ring) und Lampen, die Farben unterstützen. Achtung: Blinkendes Licht kann bei lichtempfindlichen Menschen Anfälle auslösen.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/alarm_klingel.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/alarm-klingel/alarm_klingel.yaml
```

**Manuell:** `alarm_klingel.yaml` nach `config/blueprints/automation/user/alarm_klingel.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/alarm_klingel.yaml`):

```yaml
alias: Alarm-Klingel
use_blueprint:
  path: user/alarm_klingel.yaml
  input:
    doorbell: event.haustuer_klingeln
    lights:
      - light.led_leiste
    lights_delayed:
      - light.kueche
      - light.schlafzimmer
```
