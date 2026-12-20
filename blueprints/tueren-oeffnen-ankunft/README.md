# Tür öffnen bei Ankunft (mit Bestätigung)

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Ftueren-oeffnen-ankunft%2Ftueren_oeffnen_ankunft.yaml)

Fragt bei der Ankunft auf dem Handy nach und schaltet nach der Bestätigung die Alarmanlage unscharf und schließt die Tür auf. Wird die Tür mit dem Schlüssel aufgeschlossen, wird sofort unscharf geschaltet. Für jede Person eine eigene Automation anlegen.

- **Datei:** `tueren_oeffnen_ankunft.yaml`
- **Mindestversion Home Assistant:** 2024.10.0

## Funktionsweise

- **Ankunft:** Unterschreitet das Handy den Abstand (Standard: 10 m) und ist die Tür abgeschlossen, kommt eine Nachricht mit zwei Schaltflächen. Nach einem Neustart oder Sensorausfall wird nicht gefragt.
- Erst nach „Öffnen & Entschärfen“ wird die Alarmanlage unscharf geschaltet und die Tür aufgeschlossen. Bei „Nein“ oder nach 5 Minuten (Standard) passiert nichts.
- **Schlüssel:** Wechselt das Schloss von `locked` auf `unlocked`, wird sofort unscharf geschaltet.
- Modus `parallel` (höchstens 4).

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `distance_sensor` | Sensor mit der Entfernung des Handys zum Zuhause in Metern (Integration Näherung) | – |
| `distance` | Unter dieser Entfernung gilt die Person als angekommen | `10` |
| `lock_entity` | Schloss, das aufgeschlossen wird | – |
| `alarm_panel` | Alarmanlage, z. B. Alarmo | – |
| `alarm_code` | Leer lassen, wenn zum Unscharfschalten kein Code nötig ist | leer |
| `notify_service` | Aktion der Companion-App dieser Person, z. B. notify.mobile_app_mein_handy | – |
| `title` | Titel der Nachricht | `Du kommst an!` |
| `message` | Text der Nachricht | `Alarmanlage ausschalten und Haustür öffnen?` |
| `confirm_time` | So lange gilt die Nachfrage | 5 Minuten |
| `disarm_on_unlock` | Schaltet unscharf, sobald das Schloss aufgeschlossen wird. Bei mehreren Personen nur in einer Automation einschalten | an |

„–“ heißt: keine Vorgabe, die Eingabe muss beim Anlegen der Automation gesetzt werden.

## Voraussetzungen

Ein Türschloss, eine Alarmanlage (z. B. *Alarmo*), ein Entfernungssensor aus der Integration *Näherung* (Proximity) und die Companion-App. Der Code der Alarmanlage steht im Klartext in der Automation. Deshalb die Konfiguration mit Code nicht veröffentlichen.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/tueren_oeffnen_ankunft.yaml`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/tueren-oeffnen-ankunft/tueren_oeffnen_ankunft.yaml
```

**Manuell:** `tueren_oeffnen_ankunft.yaml` nach `config/blueprints/automation/user/tueren_oeffnen_ankunft.yaml` auf dem Home-Assistant-Server kopieren.

Danach unter *Einstellungen → Automatisierungen & Szenen → Blueprints* das Blueprint öffnen und *Automatisierung erstellen* wählen.

## Beispiel

Automation, die das Blueprint verwendet (Entitäten sind Platzhalter; bei Import per Button lautet der Pfad `Cooky1985/tueren_oeffnen_ankunft.yaml`):

```yaml
alias: 'Tür öffnen bei Ankunft: Anna'
use_blueprint:
  path: user/tueren_oeffnen_ankunft.yaml
  input:
    distance_sensor: sensor.home_entfernung_anna
    lock_entity: lock.haustuer
    alarm_panel: alarm_control_panel.alarmo
    alarm_code: DEIN_CODE
    notify_service: notify.mobile_app_handy_anna
```
