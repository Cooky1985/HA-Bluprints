# Matter-Bridge - Neue Geräte automatisch aufnehmen

[![Öffnet deine Home-Assistant-Instanz und zeigt den Blueprint-Import-Dialog mit diesem Blueprint an.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FCooky1985%2FHA-Bluprints%2Fmain%2Fblueprints%2Fmatter-bridge-automatisch%2Fmatter_bridge_automatisch.yaml)

Nimmt neue Geräte automatisch in die Matterbridge auf: Neue Entitäten der gewählten Arten bekommen das Matter-Label, danach startet die Matterbridge-App neu und stellt sie über Matter bereit (z. B. für Alexa, Google Home oder Apple Home).

- **Datei:** `matter_bridge_automatisch.yaml`
- **Mindestversion Home Assistant:** 2026.12.0

## Funktionsweise

- **Neues Gerät:** Legt eine Integration eine neue Entität an, deren Art unter `auto_domains` steht, bekommt sie das Label. Entitäten ausgenommener Integrationen werden übersprungen.
- **Label von Hand:** Vergibst oder entfernst du das Label bei einer Entität selbst, wird das genauso übernommen. So kommen auch einzelne Steckdosen in die Bridge oder wieder heraus.
- **Neustart:** Die App startet erst neu, wenn während der Wartezeit keine weitere Label-Änderung kam. Mehrere neue Geräte lösen so in der Regel nur einen Neustart aus.
- Bereits vorhandene Entitäten ohne Label werden nicht angefasst.
- Entfernst du das Label wieder, bleibt es entfernt.
- *Aktionen ausführen* (manueller Start) startet die App nach der Wartezeit neu.

## Eingaben

| Eingabe | Bedeutung | Standard |
|---|---|---|
| `matter_label` | Label, nach dem matterbridge-hass filtert | – |
| `bridge_app` | Matterbridge-App, die neu gestartet wird | – |
| `auto_domains` | Arten, die automatisch aufgenommen werden | `light`, `fan` |
| `excluded_integrations` | Integrationen, die nie automatisch aufgenommen werden | `browser_mod`, `fully_kiosk`, `group` |
| `restart_delay` | Wartezeit vor dem Neustart in Sekunden | `120` |
| `after_actions` | Aktionen nach dem Neustart, z. B. eine Nachricht | keine |

„–“ heißt: keine Vorgabe, die Eingabe muss gesetzt werden.

## Voraussetzungen

- Home Assistant OS oder Supervised mit der App [Matterbridge](https://github.com/Luligu/matterbridge-home-assistant-addon)
- Plugin [matterbridge-hass](https://github.com/Luligu/matterbridge-hass) mit dem Label unter `filterByLabel`
- Integration [Spook](https://spook.boo), sie stellt die Aktion `homeassistant.add_label_to_entity` bereit

## Hinweise

- Während des Neustarts sind alle Geräte der Bridge kurz nicht über Matter erreichbar. Die Kopplung bleibt erhalten.
- Alles mit dem Label lässt sich über die gekoppelten Sprachassistenten steuern. Schlösser, Herd und Ähnliches deshalb nur bewusst aufnehmen.
- Bei `switch` werden auch Nebenfunktionen wie Kindersicherung oder LED-Anzeige aufgenommen. Steckdosen besser einzeln von Hand labeln.
- Die Bridge nicht wieder mit demselben Home Assistant koppeln, sonst gibt es doppelte Geräte.

## Einbinden

**Per Button:** Oben auf den Button klicken (beim ersten Mal fragt My Home Assistant nach der Adresse deiner Instanz), im Dialog auf *Vorschau* und dann auf *Blueprint importieren* klicken. Gespeichert wird er standardmäßig als `Cooky1985/matter_bridge_automatisch`.

**Ohne Button:** In Home Assistant unter *Einstellungen → Automatisierungen & Szenen → Blueprints* unten rechts auf *Blueprint importieren* gehen, diese Adresse einfügen, auf *Vorschau* und dann auf *Blueprint importieren* klicken:

```
https://raw.githubusercontent.com/Cooky1985/HA-Bluprints/main/blueprints/matter-bridge-automatisch/matter_bridge_automatisch.yaml
```

**Manuell:** `matter_bridge_automatisch.yaml` nach `config/blueprints/automation/user/matter_bridge_automatisch.yaml` kopieren und die Automationen neu laden.

## Beispiel

```yaml
alias: Matter-Bridge neue Geräte
use_blueprint:
  path: Cooky1985/matter_bridge_automatisch.yaml
  input:
    matter_label: matter
    bridge_app: 246dd49f_matterbridge
```
