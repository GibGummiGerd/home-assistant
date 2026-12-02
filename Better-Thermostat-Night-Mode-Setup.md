# Better Thermostat Night Mode – Einrichtung

Diese Blueprint schaltet die Thermostate nachts auf ein wählbares Nacht-Preset
(standardmäßig `sleep`) und merkt sich einen **Plan für den Morgen**:

- **Entwurf** (`input_select` + `input_datetime`): was du auf dem Dashboard
  siehst und änderst.
- **Aktiv** (`input_select` + `input_datetime`): was die Automatik tatsächlich
  am Morgen anwendet.
- **Bestätigen** (`input_button`): übernimmt den Entwurf in den aktiven Plan.

Beim Start des Nachtmodus werden Entwurf und aktiver Plan automatisch mit dem
Standard gefüllt: dem Preset, das vor der Nacht aktiv war, und der Endzeit des
Schedules. Ohne dein Zutun wird also genau das angewendet, was angezeigt wird.
Änderst du den Entwurf, gilt weiterhin der aktive Plan – bis du bestätigst.

## 1. Helfer

| Helfer | Typ | Zweck |
| --- | --- | --- |
| `input_select.thermostate_auswahl_presets` | Dropdown | Entwurf: Preset für den Morgen |
| `input_datetime.thermostate_night_mode_overwrite_time` | Datum/Uhrzeit **nur Uhrzeit** | Entwurf: Uhrzeit für den Morgen |
| `input_select.thermostate_aktiver_preset` | Dropdown | Aktiv: wird morgens angewendet |
| `input_datetime.thermostate_aktive_zeit` | Datum/Uhrzeit **nur Uhrzeit** | Aktiv: Uhrzeit, zu der angewendet wird |
| `input_button.thermostate_plan_bestaetigen` | Button | Übernimmt den Entwurf |
| `input_boolean.<dein_nachtmodus_schalter>` | Schalter (intern) | Nachtmodus läuft |
| `sensor.thermostat_aktueller_gemeinsamer_preset` | Template-Sensor | Aktueller Modus (Anzeige) |

Die beiden „aktiven“ Helfer und der interne Schalter müssen nicht bearbeitet
werden. Der aktive Plan wird auf dem Dashboard nur angezeigt.

### Alternativ per YAML

```yaml
input_select:
  thermostate_auswahl_presets:
    name: Heizung – Modus ändern
    icon: mdi:weather-sunset
    options:
      - none
      - home
      - comfort
      - eco
      - away
      - boost
      - activity

  thermostate_aktiver_preset:
    name: Heizung – aktiver Modus
    icon: mdi:weather-sunset-up
    options:
      - none
      - home
      - comfort
      - eco
      - away
      - boost
      - activity

input_datetime:
  thermostate_night_mode_overwrite_time:
    name: Heizung – Zeit ändern
    has_date: false
    has_time: true
    icon: mdi:clock-edit-outline

  thermostate_aktive_zeit:
    name: Heizung – aktive Zeit
    has_date: false
    has_time: true
    icon: mdi:clock-check-outline

input_button:
  thermostate_plan_bestaetigen:
    name: Heizung – Plan übernehmen
    icon: mdi:check
```

## 2. Blueprint einrichten

- **Thermostats**: Entitäten, Geräte, Bereiche oder ein **Label**. Für dein
  Setup: „Label“ wählen und dieselbe Gruppe wie in deinem Script/Sensor
  auswählen.
- **Night preset**: der Modus für die Nacht (Standard `sleep`). Thermostate,
  die ihn nicht anbieten, werden übersprungen.
- **Presets for the morning plan**: die Modi, die für den Morgen zur Auswahl
  stehen. Mindestens einen auswählen.
- **Draft preset helper**: `input_select.thermostate_auswahl_presets`
- **Draft time helper**: `input_datetime.thermostate_night_mode_overwrite_time`
- **Active preset helper**: `input_select.thermostate_aktiver_preset`
- **Active time helper**: `input_datetime.thermostate_aktive_zeit`
- **Confirm plan button**: `input_button.thermostate_plan_bestaetigen`
- **Night mode active helper**: `input_boolean.<dein_nachtmodus_schalter>`
- **Fallback morning time**: die Endzeit deines Nacht-Schedules (z. B.
  `06:00:00`).
- **Also switch off/away thermostats**: wie bisher.

## 3. Dashboard-Karte

Der aktive Plan wird nur angezeigt. Geändert wird der Entwurf, danach
„Plan übernehmen“.

```yaml
type: vertical-stack
cards:
  - type: markdown
    content: >-
      **Plan für morgen:** {{ states('input_select.thermostate_aktiver_preset') }}
      um {{ states('input_datetime.thermostate_aktive_zeit') }}

  - type: tile
    entity: input_select.thermostate_auswahl_presets
    name: Modus ändern
    icon: mdi:weather-sunset
    vertical: false
    features:
      - type: select-options
    features_position: inline

  - type: entities
    entities:
      - entity: input_datetime.thermostate_night_mode_overwrite_time
        name: Zeit ändern
      - entity: input_button.thermostate_plan_bestaetigen
        name: Plan übernehmen
      - entity: sensor.thermostat_aktueller_gemeinsamer_preset
        name: Aktuell
      - entity: input_boolean.dein_nachtmodus_schalter
        name: Nachtmodus läuft
        secondary_info: last-changed

  - type: button
    name: Automatik jetzt ausführen
    icon: mdi:play-circle-outline
    tap_action:
      action: perform-action
      perform_action: automation.trigger
      target:
        entity_id: automation.deine_automatisierung
```

## Verhalten

### Beim Start des Nachtmodus

1. Entwurf und aktiver Plan werden auf den Standard gesetzt:
   - Preset: der häufigste Modus vor der Nacht (`sleep` wird zu `none`).
   - Zeit: Endzeit des Schedules, sonst die Fallback-Zeit.
2. Die Thermostate werden auf das Nacht-Preset geschaltet.
3. Der interne Schalter wird eingeschaltet.

Hast du Entwurf oder Zeit vor dem Nachtstart schon geändert, bleibt deine
Eingabe erhalten und wird direkt als aktiver Plan übernommen.

### Ändern und bestätigen

1. Im Entwurf Modus und/oder Zeit ändern.
2. **Plan übernehmen** drücken.
3. Der aktive Plan wird übernommen:
   - Liegt die Zeit noch vor dir, wird der Plan am Morgen angewendet.
   - Ist die Zeit heute schon vorbei, wird das Preset **sofort** angewendet und
     der Nachtmodus beendet.

Ohne Bestätigung bleibt der bisherige aktive Plan gültig.

### Ausführen / Jetzt testen

Ein manueller Lauf (**Ausführen** oben rechts in der Automatisierung oder der
Button „Automatik jetzt ausführen“) wendet **immer das Nacht-Preset** an –
unabhängig vom Schedule-Zustand. Der Morgen-Plan wird nur vom eigenen
Zeit-Trigger und vom Bestätigen-Button angewendet.

Wichtig: Nutze den **Ausführen-Button der ganzen Automatisierung**, nicht
„Aktion ausführen“ an einer einzelnen Aktion. Letzteres führt nur diesen Schritt
aus und kennt die Variablen der Automatisierung nicht.

Nach einem manuellen Lauf erscheint eine Benachrichtigung mit der Anzahl der
Thermostate und dem gesetzten Preset. Steht dort `0 Thermostate`, liegt es an
der Entitäten-/Label-Auswahl oder am Preset.

### Am Morgen

Zur aktiven Zeit wird der aktive Modus angewendet. Danach wird der Entwurf auf
den aktiven Plan zurückgesetzt.

## Testen und Diagnose

- **Ausführen / Automatik jetzt ausführen** wendet je nach Schedule-Zustand
  das Nacht-Preset oder den aktiven Morgen-Plan an.
- **Nacht-Preset direkt testen:** Rufe dein Script
  `preset_fur_alle_thermostate_setzen` mit `preset: sleep` auf. Wenn die
  Thermostate dann auf `sleep` gehen, ist das Preset verfügbar und die
  Label-Gruppe stimmt.
- **Trace:** Einstellungen → Automatisierungen → deine Automatisierung →
  Traces. Unter „Changed variables“ siehst du `thermostat_entities`,
  `night_entities` und `draft_entities`.
- **Label prüfen:**

  ```jinja
  {{ label_devices('thermostat') }}
  {{ label_entities('thermostat') }}
  {{ label_devices('thermostat') | map('device_entities') | flatten
     | select('match', 'climate\.') | list }}
  ```

- **Night-Preset prüfen:** Ein Thermostat muss den Modus in `preset_modes`
  anbieten, sonst wird es übersprungen:

  ```jinja
  {{ state_attr('climate.dein_thermostat', 'preset_modes') }}
  ```

  Wenn `sleep` fehlt: Sleep in Better Thermostat aktivieren oder ein anderes
  **Night preset** wählen.

- **Nachholen:** Wird die Automatisierung gespeichert oder HA neu gestartet,
  während der Schedule schon an ist, wird der Nachtmodus nachgeholt.

## Hinweise und Grenzen

- **Uhrzeit-Helfer müssen „nur Uhrzeit“ sein.**
- **Schedules über Mitternacht:** Home Assistant meldet oft `00:00` statt der
  echten Endzeit; dann greift die Fallback-Uhrzeit.
- **Presets werden gefiltert:** Nur Modi, die ein Thermostat in `preset_modes`
  anbietet, werden gesetzt.
- **Mehrere Thermostate teilen sich einen Modus.**
- **Label als Ziel:** Entitäten mit Label, Entitäten von Geräten mit Label und
  Entitäten in Bereichen mit Label.
- **Neustart:** Der interne Schalter und die Helfer werden wiederhergestellt.
- **Erste Nacht:** Entwurf und aktiver Plan werden automatisch gefüllt.
