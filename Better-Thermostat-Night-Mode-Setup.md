# Better Thermostat Night Mode – Einrichtung

Die Blueprint schaltet die Thermostate nachts auf ein wählbares Nacht-Preset
(standardmäßig `sleep`) und merkt sich einen **Morgen-Plan**. Der Plan besteht
aus **Morgen-Preset** und **Morgen-Zeit** und ist auf dem Dashboard sichtbar und
änderbar. Er ist die einzige Wahrheit: Was dort steht, wird morgens angewendet.
Es gibt keine getrennten Entwurfs- und Aktiv-Helfer mehr.

Ein **Override** (bestätigter Plan) schützt den Plan davor, beim nächsten
Nachtstart überschrieben zu werden, und wird beim Nachtende verbraucht.

## Wo erstelle ich was?

| Was | Wo in Home Assistant | Details |
| --- | --- | --- |
| `input_select`, `input_datetime`, `input_button`, `input_boolean` | **Einstellungen → Geräte & Dienste → Helfer → + Helfer erstellen** (oder per YAML) | Abschnitt 1 |
| Template-Sensor `sensor.<morgen_plan>` | **Einstellungen → Geräte & Dienste → Helfer → + Helfer erstellen → Template → Template-Sensor** (empfohlen für einfache Sensoren) oder `configuration.yaml` unter `template:`, wenn du Attribute brauchst | Abschnitt 3 |
| Blueprint und Automation `automation.<nachtmodus>` | **Einstellungen → Automatisierungen & Szenen → Blueprints → Blueprint importieren**, danach **Automatisierung erstellen** | Abschnitt 2 |
| Dashboard-Karte | Dashboard öffnen → **Bearbeiten** → **+ Karte hinzufügen** → **Manuell** | Abschnitt 3 |
| `sensor.<aktueller_preset>` (optional) | Vorhandener Sensor aus deinem bisherigen Setup; sonst die Zeile aus der Karte entfernen | Abschnitt 3 |

Empfohlene Reihenfolge: Helfer anlegen → Blueprint importieren und Automation
erstellen → Template-Sensor anlegen → Dashboard-Karte hinzufügen.

## 1. Helfer

Alle Helfer werden über die Blueprint-Inputs ausgewählt; im Blueprint selbst
steht kein fester Helfername. Die `input_*`-Helfer legst du unter
**Einstellungen → Geräte & Dienste → Helfer → + Helfer erstellen** an (oder per
YAML). Die spitzen Klammern unten sind **Platzhalter** für deine Entity-IDs.
Ersetze sie in Karte, Template-Sensor und Konfiguration durch die IDs, die du
tatsächlich angelegt hast.

| Platzhalter | Typ | Zweck |
| --- | --- | --- |
| `input_select.<morgen_preset>` | Dropdown | Morgen-Preset (sichtbar, editierbar) |
| `input_datetime.<morgen_zeit>` | Datum/Uhrzeit **nur Uhrzeit** | Morgen-Zeit (sichtbar, editierbar) |
| `input_button.<plan_bestaetigen>` | Button | Plan bestätigen (Override setzen) |
| `input_boolean.<plan_override>` | Schalter (intern) | Plan ist bestätigt |
| `input_boolean.<nacht_aktiv>` | Schalter (intern) | Nacht läuft |

Die beiden internen Schalter werden nur von der Automation geführt. Der
Morgen-Plan wird direkt in den beiden sichtbaren Helfern bearbeitet.

Weitere Platzhalter in Karte, Sensor und Diagnose:

| Platzhalter | Bedeutung |
| --- | --- |
| `sensor.<morgen_plan>` | Template-Sensor für die Plan-Anzeige, den du in Abschnitt 3 anlegst |
| `automation.<nachtmodus>` | Automation, die du in Abschnitt 2 aus der Blueprint erstellst |
| `sensor.<aktueller_preset>` | **optional:** vorhandener Sensor für den aktuellen Modus; sonst Zeile aus der Karte entfernen |

### Alternativ per YAML

Das Beispiel legt die Helfer mit neutralen Objekt-IDs an. Die Objekt-IDs sind
frei wählbar; die Entity-ID ergibt sich aus Domain und Objekt-ID (z. B.
`input_select.morgen_preset`). Passe die Platzhalter unten entsprechend an.

```yaml
input_select:
  morgen_preset:
    name: Heizung – Morgen-Preset
    icon: mdi:weather-sunset
    options:
      - none
      - home
      - comfort
      - eco
      - away
      - boost
      - activity

input_datetime:
  morgen_zeit:
    name: Heizung – Morgen-Zeit
    has_date: false
    has_time: true
    icon: mdi:clock-edit-outline

input_button:
  plan_bestaetigen:
    name: Heizung – Plan bestätigen
    icon: mdi:check

input_boolean:
  plan_override:
    name: Heizung – Plan bestätigt
    icon: mdi:lock-check
```

## 2. Blueprint einrichten

Blueprint importieren: **Einstellungen → Automatisierungen & Szenen →
Blueprints → Blueprint importieren**. Nutze den Raw-Link der Datei
`https://raw.githubusercontent.com/GibGummiGerd/home-assistant/main/Better-Thermostat-Night-Mode-Improved.yaml`
oder wähle die heruntergeladene Datei aus. Alternativ kopierst du die Datei nach
`config/blueprints/automation/` und startest Home Assistant neu. Danach
**Automatisierung erstellen** wählen und die folgenden Inputs ausfüllen.

Die fertige Automation bekommt eine Entity-ID wie
`automation.heizung_nachtmodus`. Trage genau diese ID in der Dashboard-Karte
als `automation.<nachtmodus>` ein.

- **Schedule helper**: dein Nacht-Schedule.
- **Thermostats**: Entitäten, Geräte, Bereiche, Etagen oder ein **Label**. Für
  dein Setup: „Label“ wählen und dieselbe Gruppe wie in deinem Script/Sensor
  auswählen.
- **Night preset**: der Modus für die Nacht (Standard `sleep`). Thermostate,
  die ihn nicht anbieten, werden übersprungen.
- **Presets for the morning plan**: die Modi, die für den Morgen zur Auswahl
  stehen. Mindestens einen auswählen.
- **Morning plan preset helper**:
  `input_select.<morgen_preset>`
- **Morning plan time helper**:
  `input_datetime.<morgen_zeit>`
- **Confirm plan button**: `input_button.<plan_bestaetigen>`
- **Plan override helper**: `input_boolean.<plan_override>`
- **Night mode active helper**: `input_boolean.<nacht_aktiv>`
- **Fallback morning time**: die Endzeit deines Nacht-Schedules (beim Nutzer
  `09:00:00`).
- **Also switch off/away thermostats**: wie unten beschrieben.

Die Optionsliste des Morgen-Preset-Helfers wird beim Nachtstart automatisch mit
**Presets for the morning plan** synchronisiert.

## 3. Dashboard

Der Morgen-Plan ist ein einfacher, state-basierter Template-Sensor. Dafür ist
der **Template-Helper in der Oberfläche** der empfohlene Weg: kein YAML, kein
Neustart, später jederzeit über die Helfer-Liste editierbar.

Die YAML-Variante brauchst du nur, wenn du die zusätzlichen Attribute
(`preset`, `zeit`, `nacht_aktiv`, `override`) verwenden willst. Attribute lassen
sich im UI-Helper laut aktueller Home-Assistant-Dokumentation nicht anlegen.
Für die Dashboard-Karte reicht der State; die Attribute sind optional.

Die Karte fügst du in beiden Fällen danach im Dashboard hinzu: Dashboard öffnen
→ **Bearbeiten** → **+ Karte hinzufügen** → **Manuell** → YAML einfügen.

### Variante A: Template-Helper in der UI (empfohlen)

1. **Einstellungen → Geräte & Dienste → Helfer → + Helfer erstellen**.
2. **Template** wählen, dann **Template-Sensor**.
3. **Name:** `Morgen-Plan` (daraus wird `sensor.morgen_plan`).
4. **State template:**

   ```jinja
   {{ states('input_select.<morgen_preset>') }} um {{ states('input_datetime.<morgen_zeit>')[:5] }}
   ```

5. **Submit**. Der Sensor ist sofort verfügbar; kein Neustart nötig.

Die Entity-ID steht anschließend in der Helfer-Liste. Trage sie in der Karte
als `sensor.<morgen_plan>` ein.

### Variante B: YAML (nur mit Attributen nötig)

Wenn du `preset`, `zeit`, `nacht_aktiv` und `override` als Attribute brauchst,
nimm die YAML-Variante. Sie gehört in `configuration.yaml` unter `template:`.
Existiert `template:` bereits, ergänze nur den Listeneintrag. Danach
**Entwicklerwerkzeuge → YAML → Template-Entitäten** neu laden (oder Home
Assistant neu starten).

```yaml
template:
  - sensor:
      - name: "Morgen-Plan"
        unique_id: morgen_plan
        state: >-
          {% set preset = states('input_select.<morgen_preset>') %}
          {% set zeit = states('input_datetime.<morgen_zeit>')[:5] %}
          {{ preset }} um {{ zeit }}
        attributes:
          preset: "{{ states('input_select.<morgen_preset>') }}"
          zeit: "{{ states('input_datetime.<morgen_zeit>')[:5] }}"
          nacht_aktiv: "{{ is_state('input_boolean.<nacht_aktiv>', 'on') }}"
          override: "{{ is_state('input_boolean.<plan_override>', 'on') }}"
```

Hinweis: Das alte Format `sensor: - platform: template` wird nicht mehr
unterstützt; Home Assistant zeigt dafür eine Reparatur an.

Offizielle Doku: <https://www.home-assistant.io/integrations/template/>

### Karte

```yaml
type: vertical-stack
cards:
  - type: markdown
    content: >-
      {%- set night = 'input_boolean.<nacht_aktiv>' %}
      {%- set override = 'input_boolean.<plan_override>' %}
      {%- set plan_sensor = 'sensor.<morgen_plan>' %}
      {%- set plan_time = 'input_datetime.<morgen_zeit>' %}
      **Nachtmodus:** {{ 'läuft' if is_state(night,'on') else 'inaktiv' }}
      · **Danach:** {{ states(plan_sensor) }}
      {%- if is_state(override,'on') %} · bestätigt{% endif %}
      {%- if is_state(night,'on') %}
      {%- set start = states[night].last_changed %}
      {%- set target = today_at(states(plan_time)) %}
      {%- set target = target if target > start else target + timedelta(days=1) %}
      {%- if now() >= target %}
      ⚠️ Zeit liegt in der Vergangenheit – bitte bestätigen.
      {%- endif %}
      {%- endif %}

  - type: tile
    entity: input_select.<morgen_preset>
    name: Morgen-Preset
    features:
      - type: select-options

  - type: entities
    entities:
      - entity: input_datetime.<morgen_zeit>
        name: Morgen-Zeit
      - entity: input_button.<plan_bestaetigen>
        name: Plan bestätigen
      - entity: sensor.<aktueller_preset>
        name: Aktuell

  - type: grid
    columns: 2
    square: false
    cards:
      - type: button
        name: Nacht jetzt starten
        icon: mdi:play-circle-outline
        tap_action:
          action: perform-action
          perform_action: automation.trigger
          target:
            entity_id: automation.<nachtmodus>
          data:
            variables:
              manual_action: start_night
      - type: button
        name: Nacht jetzt beenden
        icon: mdi:stop-circle-outline
        tap_action:
          action: perform-action
          perform_action: automation.trigger
          target:
            entity_id: automation.<nachtmodus>
          data:
            variables:
              manual_action: end_night
```

In den `entity:`-Feldern der Karten kannst du keine Jinja-Variablen verwenden;
ersetze dort die Platzhalter direkt durch deine Entity-IDs. Im Markdown-Text
sind die IDs als Jinja-Variablen gesetzt, damit sie nur an einer Stelle stehen.

## 4. Verhalten

Das **Nachtfenster** beginnt mit dem Start des Schedules und endet mit der
Morgen-Zeit.

### Nachtstart

Ausgelöst durch den Schedule (`off → on`) oder einen manuellen Lauf bei
inaktiver Nacht.

1. **Default-Preset** ermitteln: häufigstes `preset_mode` aller Thermostate;
   `sleep` wird zu `none` (Vorher-Zustand unbekannt).
2. **Default-Zeit** ermitteln: Ende des laufenden Schedules. Ist der Wert
   `00:00` oder liefert der Schedule kein verwertbares Ende, wird die
   **Fallback morning time** verwendet. Ist der Schedule aus, gilt ebenfalls der
   Fallback (sein nächstes Event ist der nächste Start, nicht das Ende).
3. Ist der **Override aus**: Morgen-Preset = Default-Preset (validiert gegen die
   erlaubten Presets), Morgen-Zeit = Default-Zeit. Ist der **Override an**:
   Plan unverändert lassen, nur das Preset validieren.
4. Nacht aktiv einschalten.
5. Nacht-Preset auf alle geeigneten Thermostate setzen. `away`-Thermostate
   bleiben unangetastet, solange „Also switch Away thermostats“ aus ist.
6. Benachrichtigung mit Plan, Anzahl und übersprungenen Gründen.

### Nachtende

Ausgelöst durch die **Morgen-Zeit**, den Button „Nacht jetzt beenden“ oder einen
Catch-up mit überfälliger Zeit. Der Schedule-Ausgang beendet die Nacht nicht.

1. Plan-Preset validieren.
2. Zielmenge:
   - **Override an** → alle geeigneten Thermostate, `away` eingeschlossen.
   - **Override aus** → nur Thermostate, die **noch** im Nacht-Preset stehen.
3. Preset anwenden.
4. Nacht aktiv aus, Override aus (verbraucht).
5. Benachrichtigung mit Anzahl und übersprungenen Thermostaten.

### Bestätigen

1. Preset validieren (ungültig → erster erlaubter Wert).
2. Override einschalten.
3. Prüfen, ob die Morgen-Zeit nach dem Nachtstart bereits erreicht ist.
4. Wenn die Nacht aktiv **und** die Zeit fällig ist: Plan sofort auf alle
   geeigneten Thermostate anwenden, Nacht beenden, Override verbrauchen.
5. Sonst: Plan gespeichert; er gilt für die nächste Nacht.

Eine geänderte Morgen-Zeit wird **nicht** automatisch angewendet. Der
Time-Trigger rendert bei einer Änderung zwar neu, würde aber erst am nächsten
Tag feuern. Deshalb zeigt die Karte einen Warnhinweis, solange die Morgen-Zeit
für die laufende Nacht überschritten ist. Bestätigen wendet sie dann sofort an.

### Manueller Lauf

Über den **Ausführen**-Button der ganzen Automatisierung oder
`automation.trigger`, optional mit `variables.manual_action`:

| `manual_action` | Verhalten |
| --- | --- |
| `start_night` oder leer | Nacht inaktiv → vollständiger Nachtstart; Nacht aktiv → nur Nacht-Preset erneut anwenden, Plan unberührt |
| `end_night` | Plan anwenden (Override-Regel) und Nacht beenden |
| `confirm` | wie der Bestätigen-Button |

Ein **manueller Eingriff** an einem Thermostat (Preset-Änderung, die nicht vom
Nachtmodus stammt) beendet die Nachtkontrolle für dieses Thermostat bis zum
Morgen: Beim erneuten Anwenden des Nacht-Presets werden nur Thermostate
angefasst, die noch im Nacht-Preset stehen. Der Morgen-Apply fasst es ebenfalls
nicht an (außer bei einem bestätigten Override).

Wichtig: Nutze den **Ausführen-Button der ganzen Automatisierung**, nicht
„Aktion ausführen“ an einer einzelnen Aktion. Letzteres führt nur diesen Schritt
aus und kennt die Variablen der Automatisierung nicht.

### Catch-up (HA-Start / Automation-Reload)

- Nacht aktiv + Morgen-Zeit fällig → Nacht beenden (verpasste Zeit nachholen).
- Nacht aktiv + nicht fällig → Nacht-Preset erneut anwenden; manuell geänderte
  Thermostate bleiben dabei unangetastet.
- Nacht inaktiv → nichts. Ein Reload nach einem frühen Nachtende startet die
  Nacht nicht wieder. Dafür gibt es den Button „Nacht jetzt starten“.

## 5. Testfälle

| # | Szenario | Erwartung |
| --- | --- | --- |
| 1 | Abends `away`, Nachtstart 00:00 | Keine Thermostate auf `sleep`; Plan = `away`; morgens wird **nichts** überschrieben |
| 2 | Abends `home`, Nachtstart 00:00 | Alle auf `sleep`; morgens `home` |
| 3 | 02:00 heim, manuell `home` | Bleibt `home`; morgens kein Away-Reset |
| 4 | 02:00 heim, Plan auf `home` + bestätigen | Plan `home`; morgens `home` auf alle geeigneten (Override) |
| 5 | 07:00 Zeit 09:00 → 08:00 + bestätigen | Anwendung um 08:00 |
| 6 | 08:30 Zeit → 08:00 + bestätigen | Sofort angewendet, Nacht beendet |
| 7 | Manueller Lauf 22:00 (Schedule aus) | Voller Nachtstart, Ende morgen 09:00 |
| 8 | Manueller Lauf 02:00 (Nacht läuft) | Nur Nacht-Preset erneut, Plan unverändert |
| 9 | HA-Neustart 03:00 | Nacht-Preset erneut, Plan unverändert |
| 10 | HA-Neustart 08:30, Zeit 08:00 | Nacht wird beendet, Plan angewendet |
| 11 | HA-Neustart 08:30 nach frühem Nachtende | Kein Neustart der Nacht |
| 12 | Schedule mit zwei Blöcken | Zweiter `on`-Trigger nur Nacht-Preset erneut; manuelle Änderungen bleiben |

## 6. Migration vom alten Draft/Aktiv-Modell

1. `input_boolean.<plan_override>` anlegen.
2. Blueprint ersetzen und die Automation neu konfigurieren:
   - **Morning plan preset helper** → `input_select.<morgen_preset>`
   - **Morning plan time helper** →
     `input_datetime.<morgen_zeit>`
   - **Confirm plan button** → `input_button.<plan_bestaetigen>`
   - **Plan override helper** → `input_boolean.<plan_override>`
   - **Night mode active helper** → `input_boolean.<nacht_aktiv>`
   - **Fallback morning time** → `09:00:00`
3. Dashboard-Karte und Template-Sensor aus Abschnitt 3 übernehmen.
4. Die bisherigen Entwurfs-Helfer bleiben bestehen und werden zu den
   Morgen-Plan-Helfern. Die beiden bisherigen Aktiv-Helfer aus dem alten Modell
   (aktiver Preset und aktive Zeit) löschen.

Der sichtbare Plan ist danach die einzige Wahrheit. Es gibt keine versteckten
zweiten Helfer mehr, die morgens etwas anderes anwenden könnten.

## 7. Testen und Diagnose

- **Nacht-Preset direkt testen:** **Entwicklerwerkzeuge → Aktionen →
  `climate.set_preset_mode`**, Ziel = deine Thermostate, `preset_mode: sleep`.
  Wenn die Thermostate dann auf `sleep` gehen, ist das Preset verfügbar und die
  Label-Gruppe stimmt. Alternativ kannst du dein eigenes Script aufrufen.
- **Trace:** Einstellungen → Automatisierungen → deine Automatisierung →
  Traces. Unter „Changed variables“ siehst du `thermostat_entities`,
  `night_entities`, `morning_entities` und `override_entities`.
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

- **Plan prüfen:** `input_select.<morgen_preset>` und
  `input_datetime.<morgen_zeit>` zeigen genau das, was
  morgens angewendet wird.

## 8. Hinweise und Grenzen

- **Uhrzeit-Helfer müssen „nur Uhrzeit“ sein.**
- **Schedules über Mitternacht:** Home Assistant meldet oft `00:00` statt der
  echten Endzeit; dann greift die Fallback-Uhrzeit. Der Fallback muss das echte
  Schedule-Ende sein.
- **Nur die Morgen-Zeit beendet die Nacht.** Endet der Schedule früher, läuft
  die Nacht trotzdem bis zur Morgen-Zeit.
- **Presets werden gefiltert:** Nur Modi, die ein Thermostat in `preset_modes`
  anbietet, werden gesetzt.
- **Away bleibt away:** Ohne Override fasst der Morgen-Apply nur Thermostate an,
  die noch im Nacht-Preset stehen. Manuell auf `home` gebrachte Thermostate
  bleiben `home`.
- **Ein bestätigter Plan überlebt den nächsten Nachtstart** und wird beim
  Nachtende verbraucht.
- **Kein automatisches Nachführen** bei Ankunft während der Nacht (noch keine
  Presence-Automatik).
- **Neustart:** Der interne Schalter und die Helfer werden wiederhergestellt.
  Eine inaktive Nacht wird nach einem Neustart nicht automatisch gestartet.
