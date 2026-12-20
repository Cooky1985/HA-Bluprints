# Haustürklingel: Kamera-Pop-up auf dem Tablet

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fhaustuerklingel-popup%2Fhaustuerklingel_popup.yaml)

Schaltet beim Klingeln den Bildschirm eines Tablets ein und zeigt das Live-Bild der Türkamera als Vollbild-Pop-up.

- **Datei:** `haustuerklingel_popup.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- Ausgelöst wird, wenn die Klingel-Entität ein neues Ereignis meldet. Kommt die Klingel nur aus `unavailable` zurück, passiert nichts.
- Der Bildschirm wird eingeschaltet, der Bildschirmschoner ausgeschaltet. Dann wird bis zu 20 Sekunden auf den Browser gewartet.
- Das Pop-up mit dem Live-Bild schließt sich nach 30 Sekunden (Standard).
- Danach laufen die Aktionen aus `extra_actions`.
- Modus `single`.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `doorbell` | Ereignis-Entität der Klingel (Domain event), die nur das Klingeln meldet | – |
| `camera` | Kamera, deren Live-Bild gezeigt wird | – |
| `screen_switch` | Schalter für den Bildschirm des Tablets | – |
| `screensaver_switch` | Schalter für den Bildschirmschoner des Tablets | – |
| `browser_sensor` | Sensor, der den verbundenen Browser meldet | – |
| `browser_state` | Meldet der Sensor diesen Wert, ist der Tablet-Browser verbunden | `Tablet` |
| `browser_id` | Browser-ID des Tablets in Browser Mod | – |
| `popup_seconds` | Nach dieser Zeit schließt sich das Pop-up | `30` |
| `extra_actions` | Laufen, nachdem das Pop-up geöffnet wurde, z. B. Lampen blinken lassen | leer |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Die Integration *Browser Mod*, ein Tablet mit schaltbarem Bildschirm (z. B. *Fully Kiosk Browser*), ein Sensor für den verbundenen Browser, eine Klingel mit `event`-Entität und eine Kamera.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/haustuerklingel_popup.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/haustuerklingel-popup/haustuerklingel_popup.yaml
```

**Manuell:** `haustuerklingel_popup.yaml` nach `config/blueprints/automation/user/haustuerklingel_popup.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/haustuerklingel_popup.yaml`):

```yaml
alias: 'Haustürklingel: Pop-up'
use_blueprint:
  path: user/haustuerklingel_popup.yaml
  input:
    doorbell: event.haustuer_klingeln
    camera: camera.haustuer
    screen_switch: switch.tablet_bildschirm
    screensaver_switch: switch.tablet_bildschirmschoner
    browser_sensor: sensor.tablet_browser_id
    browser_id: Tablet
```
