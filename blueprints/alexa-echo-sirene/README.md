# Alexa Echo als Sirene nutzen

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Falexa-echo-sirene%2Falexa_echo_sirene.yaml)

Spielt bei einem Alarm einen Sirenenton in voller Lautstärke auf einem Echo ab und stellt danach den vorherigen Zustand wieder her.

- **Datei:** `alexa_echo_sirene.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Wechselt die Alarmanlage auf `triggered`, wird der Zustand des Echos gespeichert, die Lautstärke gesetzt und der Ton abgespielt.
- Der Ton wird einmal abgespielt und nicht wiederholt.
- Nach dem Unscharfschalten, spätestens nach 10 Minuten (Standard), wird gestoppt und der vorherige Zustand wiederhergestellt.
- Modus `restart`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `alarm_panel` | Alarmanlage, z. B. Alarmo | – |
| `speaker` | Echo (`media_player`) aus der Integration Alexa Devices, das als Sirene dient | – |
| `sound` | Name des Alexa-Sounds, möglich sind die Töne der Aktion `alexa_devices.send_sound` | `amzn_sfx_scifi_alarm_04` |
| `volume` | Lautstärke beim Alarm (1 = voll) | `1` |
| `max_duration` | Spätestens nach dieser Zeit wird beendet | 10 Minuten |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Eine Alarmanlage in Home Assistant (z. B. *Alarmo*) und die offizielle Integration *Alexa Devices*. Das Blueprint ersetzt keine echte Alarmsirene.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/alexa_echo_sirene.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/alexa-echo-sirene/alexa_echo_sirene.yaml
```

**Manuell:** `alexa_echo_sirene.yaml` nach `config/blueprints/automation/user/alexa_echo_sirene.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/alexa_echo_sirene.yaml`):

```yaml
alias: Alexa Echo als Sirene
use_blueprint:
  path: user/alexa_echo_sirene.yaml
  input:
    alarm_panel: alarm_control_panel.alarmo
    speaker: media_player.wohnzimmer
```
