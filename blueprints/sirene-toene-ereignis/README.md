# Sirene: Töne je nach Ereignis

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fsirene-toene-ereignis%2Fsirene_toene_ereignis.yaml)

Spielt auf einer Sirene einmalige Hinweistöne, wenn es klingelt und wenn die Alarmanlage scharf oder unscharf geschaltet wird.

- **Datei:** `sirene_toene_ereignis.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Ausgelöst wird beim Klingeln, beim Scharfschalten und beim Unscharfschalten der Alarmanlage.
- Läuft die Sirene bereits oder meldet ein Rauchmelder Alarm, wird kein Hinweiston gespielt.
- Wird ein ausgelöster Alarm unscharf geschaltet, ertönt kein Hinweiston.
- Modus `queued` (höchstens 5).

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `doorbell` | Ereignis-Entität der Klingel (Domain event), die nur das Klingeln meldet | – |
| `alarm_panel` | Alarmanlage, z. B. Alarmo | – |
| `smoke_sensors` | Rauchmelder (an = Alarm) | leer |
| `siren_switch` | Schalter, der die Sirene startet und stoppt | – |
| `sound_select` | Auswahl-Entität für den Sirenenton | – |
| `volume_select` | Auswahl-Entität für die Lautstärke | – |
| `duration_number` | Zahlen-Entität für die Dauer in Sekunden | – |
| `sound_enable` | Schalter, der den Ton der Sirene freigibt | – |
| `light_enable` | Schalter, der das Blitzlicht der Sirene freigibt | – |
| `toene` | Einstellungen je Ereignis: ton und laut müssen Optionen der Sirene sein, dauer in Sekunden, licht true oder false | siehe unten |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

Vorgabe für `toene`:

```yaml
klingel:
  ton: chime_doorbell
  laut: medium
  dauer: 5
  licht: false
scharf:
  ton: tone_chirp
  laut: low
  dauer: 1
  licht: false
unscharf:
  ton: tone_hi_lo
  laut: low
  dauer: 1
  licht: false
```

## Voraussetzungen

Eine Sirene, deren Ton, Lautstärke, Dauer und Licht über eigene Entitäten einstellbar sind (z. B. über Zigbee2MQTT), eine Alarmanlage und eine Klingel mit `event`-Entität. Für wiederholte Alarme gibt es [`sirene-alarme-wiederholen`](../sirene-alarme-wiederholen/).

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/sirene_toene_ereignis.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/sirene-toene-ereignis/sirene_toene_ereignis.yaml
```

**Manuell:** `sirene_toene_ereignis.yaml` nach `config/blueprints/automation/user/sirene_toene_ereignis.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/sirene_toene_ereignis.yaml`):

```yaml
alias: 'Sirene: Hinweistöne'
use_blueprint:
  path: user/sirene_toene_ereignis.yaml
  input:
    doorbell: event.haustuer_klingeln
    alarm_panel: alarm_control_panel.alarmo
    smoke_sensors:
      - binary_sensor.rauchmelder_flur
    siren_switch: switch.sirene
    sound_select: select.sirene_ton
    volume_select: select.sirene_lautstaerke
    duration_number: number.sirene_dauer
    sound_enable: switch.sirene_ton_aktiv
    light_enable: switch.sirene_licht_aktiv
```
