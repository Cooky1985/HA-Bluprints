# Haustürklingel: Benachrichtigung Handy und Alexa

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fhaustuerklingel-benachrichtigung%2Fhaustuerklingel_benachrichtigung.yaml)

Führt beim Klingeln an der Haustür eigene Aktionen aus (z. B. eine Push-Nachricht mit Kamerabild) und sagt es auf den gewählten Echo-Geräten an.

- **Datei:** `haustuerklingel_benachrichtigung.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Ausgelöst wird, wenn die Klingel-Entität ein neues Ereignis meldet. Kommt die Klingel nur aus `unavailable` zurück, passiert nichts.
- Zuerst laufen die Aktionen aus `push_actions`, danach kommt die Ansage über `notify.send_message`. Ist kein Lautsprecher gewählt, entfällt die Ansage.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `doorbell` | Ereignis-Entität der Klingel (Domain event), die nur das Klingeln meldet | – |
| `camera` | Kamera an der Tür, steht in den Aktionen als Variable camera zur Verfügung | – |
| `push_actions` | Zum Beispiel eine Push-Nachricht aufs Handy. In Texten stehen die Variablen title, message und camera zur Verfügung | leer |
| `alexa_speakers` | Durchsagen-Entitäten (`notify`) der Echo-Geräte aus der Integration Alexa Devices. Leer lassen für keine Ansage | leer |
| `title` | Titel der Nachricht | `Es klingelt an der Haustür` |
| `message` | Text der Nachricht | `Jemand steht vor der Haustür.` |
| `announcement` | Text der Alexa-Ansage | `Es klingelt an der Haustür.` |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Eine Klingel mit `event`-Entität (z. B. Ring) und eine Kamera. Für die Ansage die offizielle Integration *Alexa Devices*. Das Beispiel nutzt die Companion-App für Android.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/haustuerklingel_benachrichtigung.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/haustuerklingel-benachrichtigung/haustuerklingel_benachrichtigung.yaml
```

**Manuell:** `haustuerklingel_benachrichtigung.yaml` nach `config/blueprints/automation/user/haustuerklingel_benachrichtigung.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/haustuerklingel_benachrichtigung.yaml`):

```yaml
alias: 'Haustürklingel: Handy und Alexa'
use_blueprint:
  path: user/haustuerklingel_benachrichtigung.yaml
  input:
    doorbell: event.haustuer_klingeln
    camera: camera.haustuer
    alexa_speakers:
      - notify.kueche_durchsagen
    push_actions:
      - action: notify.mobile_app_mein_handy
        continue_on_error: true
        data:
          title: '{{ title }}'
          message: '{{ message }}'
          data:
            channel: Türklingel
            importance: high
            ttl: 0
            priority: high
            tag: haustuerklingel
            fullScreenIntent: true
            image: /api/camera_proxy/{{ camera }}
            clickAction: entityId:{{ camera }}
```
