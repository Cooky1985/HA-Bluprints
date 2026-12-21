# Sirene: Alarme wiederholen

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fsirene-alarme-wiederholen%2Fsirene_alarme_wiederholen.yaml)

Spielt auf einer Sirene je nach Alarm einen eigenen Ton und wiederholt ihn, solange der Alarm ansteht. Vorrang haben in dieser Reihenfolge Rauch, Einbruch, Wasser, Sabotage, Kühlschrank und Türkontakte (z. B. Serverschrank).

- **Datei:** `sirene_alarme_wiederholen.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Ausgelöst wird, wenn ein Melder an- oder ausgeht oder die Alarmanlage `triggered` erreicht oder verlässt.
- Solange ein Alarm ansteht, wird der Ton eingestellt, die Sirene gestartet und nach Dauer plus Pause neu geprüft. Stehen mehrere Alarme an, gilt der Vorrang Rauch, Einbruch, Wasser, Sabotage, Kühlschrank, Türkontakte.
- Türkontakte alarmieren sofort beim Öffnen, die Kühlschranktür erst, wenn sie die Wartezeit durchgehend offen war. Beide wiederholen, bis die Tür zu ist.
- Steht kein Alarm mehr an, wird die Sirene ausgeschaltet.
- Zum Stoppen trotz Alarm die Automation ausschalten und die Sirene über ihren Schalter beenden.
- Modus `restart`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `alarm_panel` | Alarmanlage, z. B. Alarmo | – |
| `smoke_sensors` | Rauchmelder (an = Alarm) | leer |
| `water_sensors` | Wasserlecksensoren (an = Wasser) | leer |
| `tamper_sensors` | Sabotagekontakte, z. B. der Sirene (an = Sabotage) | leer |
| `door_sensors` | Kontakte, die sofort alarmieren, z. B. ein Serverschrank (an = geöffnet) | leer |
| `fridge_sensors` | Türkontakte, die erst nach der Wartezeit alarmieren (an = geöffnet) | leer |
| `fridge_delay` | Wartezeit der Kühlschranktür in Sekunden | `30` |
| `siren_switch` | Schalter, der die Sirene startet und stoppt | – |
| `sound_select` | Auswahl-Entität für den Sirenenton | – |
| `volume_select` | Auswahl-Entität für die Lautstärke | – |
| `duration_number` | Zahlen-Entität für die Dauer in Sekunden | – |
| `sound_enable` | Schalter, der den Ton der Sirene freigibt | – |
| `light_enable` | Schalter, der das Blitzlicht der Sirene freigibt | – |
| `toene` | Einstellungen je Ereignis: ton und laut müssen Optionen der Sirene sein, dauer und pause in Sekunden, licht true oder false | siehe unten |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

Vorgabe für `toene`:

```yaml
rauch:
  ton: siren_emergency
  laut: max
  dauer: 180
  pause: 3
  licht: true
einbruch:
  ton: siren_classic
  laut: max
  dauer: 180
  pause: 3
  licht: true
wasser:
  ton: siren_warning
  laut: high
  dauer: 60
  pause: 5
  licht: true
sabotage:
  ton: siren_rapid
  laut: high
  dauer: 30
  pause: 5
  licht: true
kuehlschrank:
  ton: tone_intermittent
  laut: low
  dauer: 5
  pause: 25
  licht: false
tuer:
  ton: tone_pulse
  laut: medium
  dauer: 5
  pause: 25
  licht: true
```

## Voraussetzungen

Eine Sirene, deren Ton, Lautstärke, Dauer und Licht über eigene Entitäten einstellbar sind (z. B. über Zigbee2MQTT), und eine Alarmanlage. Die Namen der Töne müssen zur Sirene passen. Das Blueprint ersetzt keine zugelassenen Rauchmelder.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/sirene_alarme_wiederholen.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/sirene-alarme-wiederholen/sirene_alarme_wiederholen.yaml
```

**Manuell:** `sirene_alarme_wiederholen.yaml` nach `config/blueprints/automation/user/sirene_alarme_wiederholen.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/sirene_alarme_wiederholen.yaml`):

```yaml
alias: 'Sirene: Alarme wiederholen'
use_blueprint:
  path: user/sirene_alarme_wiederholen.yaml
  input:
    alarm_panel: alarm_control_panel.alarmo
    smoke_sensors:
      - binary_sensor.rauchmelder_flur
    water_sensors:
      - binary_sensor.wassermelder_bad
    door_sensors:
      - binary_sensor.serverschrank_tuer
    fridge_sensors:
      - binary_sensor.kuehlschrank_tuer
    siren_switch: switch.sirene
    sound_select: select.sirene_ton
    volume_select: select.sirene_lautstaerke
    duration_number: number.sirene_dauer
    sound_enable: switch.sirene_ton_aktiv
    light_enable: switch.sirene_licht_aktiv
```
