# Müllerinnerung mit Pop-up

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fmuellerinnerung-popup%2Fmuellerinnerung_popup.yaml)

Erinnert ans Rausstellen der Mülltonnen: sofort über eigene Aktionen (z. B. Push-Nachricht) und als Pop-up auf einem Tablet, sobald dessen Browser mit Home Assistant verbunden ist.

- **Datei:** `muellerinnerung_popup.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Ausgelöst wird, wenn der Zeitplan angeht oder der Taster gedrückt wird.
- Erinnert wird nur, wenn der Müll-Sensor eine Abholung meldet.
- Zuerst laufen die Aktionen aus `push_actions`, dann wird der Tablet-Bildschirm eingeschaltet.
- Sobald der Tablet-Browser verbunden ist, öffnet sich nach 20 Sekunden das Pop-up zum Taster. Nach 6 Stunden (Standard) ohne Verbindung endet die Automation.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `schedule` | Zeitplan-Helfer. Erinnert wird, wenn er angeht | – |
| `button` | Taster zum Auslösen von Hand. Er wird auch im Pop-up angezeigt | – |
| `waste_sensor` | Sensor, dessen Text als Nachricht verwendet wird | – |
| `no_waste_text` | Meldet der Sensor genau diesen Text, wird nicht erinnert | `Du musst morgen keine Tonne rausstellen.` |
| `title` | Titel der Nachricht | `Müllerinnerung` |
| `push_actions` | Zum Beispiel eine Push-Nachricht aufs Handy. In Texten stehen die Variablen title und message zur Verfügung | leer |
| `screen_switch` | Schalter für den Bildschirm des Tablets | – |
| `screensaver_switch` | Schalter für den Bildschirmschoner des Tablets | – |
| `browser_sensor` | Sensor, der den verbundenen Browser meldet | – |
| `browser_state` | Meldet der Sensor diesen Wert, ist der Tablet-Browser verbunden | `Tablet` |
| `browser_id` | Browser-ID des Tablets in Browser Mod | `Tablet` |
| `max_wait` | So lange wird auf den Tablet-Browser gewartet | 6 Stunden |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Die Integration *Browser Mod*, ein Tablet mit schaltbarem Bildschirm (z. B. *Fully Kiosk Browser*), ein Zeitplan-Helfer, ein `input_button` und ein Sensor mit dem Text zur nächsten Abholung.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/muellerinnerung_popup.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/muellerinnerung-popup/muellerinnerung_popup.yaml
```

**Manuell:** `muellerinnerung_popup.yaml` nach `config/blueprints/automation/user/muellerinnerung_popup.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/muellerinnerung_popup.yaml`):

```yaml
alias: Müllerinnerung
use_blueprint:
  path: user/muellerinnerung_popup.yaml
  input:
    schedule: schedule.muellerinnerung
    button: input_button.muellerinnerung
    waste_sensor: sensor.muellabholung_morgen
    push_actions:
      - action: notify.mobile_app_mein_handy
        continue_on_error: true
        data:
          title: '{{ title }}'
          message: '{{ message }}'
    screen_switch: switch.tablet_bildschirm
    screensaver_switch: switch.tablet_bildschirmschoner
    browser_sensor: sensor.tablet_browser_id
```
