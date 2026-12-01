# Better Thermostat Night Mode – Einrichtung

Diese Blueprint schaltet die Better-Thermostat-Thermostate nachts auf ein
wählbares Nacht-Preset (standardmäßig `sleep`).
Anders als vorher wird der Modus für den nächsten Morgen nicht mehr nur
unsichtbar gespeichert, sondern in zwei Helfer geschrieben, die du auf dem
Dashboard siehst und ändern kannst:

| Helfer | Typ | Zweck |
| --- | --- | --- |
| `input_select.bt_night_mode_next_preset` | Dropdown | Preset, das am Morgen angewendet wird |
| `input_datetime.bt_night_mode_morning_time` | Datum/Uhrzeit **nur Uhrzeit** | Uhrzeit, zu der das Preset am Morgen angewendet wird |
| `input_boolean.bt_night_mode_active` | Schalter (intern) | Merkt sich, ob gerade eine Nacht zum Wiederherstellen offen ist |

Der interne Schalter muss nicht auf dem Dashboard erscheinen. Er sorgt dafür,
dass die Wiederherstellung auch nach einem Neustart von Home Assistant noch
funktioniert.

## 1. Helfer anlegen

### Über die Benutzeroberfläche

1. **Einstellungen → Geräte & Dienste → Helfer → Helfer erstellen**
2. **Dropdown** anlegen:
   - Name: `Heizung – Modus am Morgen`
   - Optionen (eine pro Zeile):
     `none`, `home`, `comfort`, `eco`, `away`, `boost`, `activity`
   - Icon: `mdi:home-thermometer`

   Die Blueprint hält die Optionen dieses Dropdowns beim Start des
   Nachtmodus mit der Auswahl „Presets for the morning plan“ synchron. Du
   kannst die Liste hier also schon passend eintragen; die Blueprint ist
   danach die maßgebliche Quelle.
3. **Datum und/oder Uhrzeit** anlegen:
   - Name: `Heizung an um`
   - **Nur Uhrzeit** auswählen (Datum deaktiviert!)
   - Icon: `mdi:clock-outline`
4. **Schalter** anlegen:
   - Name: `Nachtmodus aktiv`
   - Icon: `mdi:weather-night`

Die von der Oberfläche vergebenen Entity-IDs können von den Beispielen
abweichen. Das ist kein Problem: In der Blueprint werden die Helfer über
Auswahlfelder zugewiesen. Nur die Dashboard-Karte unten muss dann angepasst
werden.

### Bedeutung der Preset-Werte

| Wert | Bedeutung |
| --- | --- |
| `none` | Normal / manuell |
| `home` | Zu Hause |
| `comfort` | Komfort |
| `eco` | Sparmodus |
| `away` | Abwesend |
| `boost` | Boost |
| `activity` | Aktiv |

`sleep` ist standardmäßig der Nacht-Preset und deshalb nicht in der
Morgen-Liste. Wenn du ihn auch morgens anbieten willst, kannst du ihn unter
„Presets for the morning plan“ zusätzlich auswählen.

### Alternativ per YAML

Falls du deine Helfer in `configuration.yaml` oder einem Paket pflegst:

```yaml
input_select:
  bt_night_mode_next_preset:
    name: Heizung – Modus am Morgen
    icon: mdi:home-thermometer
    options:
      - none
      - home
      - comfort
      - eco
      - away
      - boost
      - activity

input_datetime:
  bt_night_mode_morning_time:
    name: Heizung an um
    has_date: false
    has_time: true
    icon: mdi:clock-outline

input_boolean:
  bt_night_mode_active:
    name: Nachtmodus aktiv
    icon: mdi:weather-night
```

## 2. Blueprint einrichten

Beim Erstellen bzw. Bearbeiten der Automatisierung aus der Blueprint:

- **Thermostats**: deine Better-Thermostat-Gruppe. Du kannst Entitäten,
  Geräte, Bereiche oder ein **Label** wählen. Für dein Setup: „Label“ wählen
  und `thermostat` bzw. `Thermostate` auswählen – dieselbe Gruppe wie in
  deinem Script und deinem Sensor.
- **Night preset**: der Modus, der nachts gesetzt wird. Standard ist `sleep`.
  Thermostate, die diesen Modus nicht anbieten, werden übersprungen.
- **Presets for the morning plan**: die Modi, die für den Morgen zur Auswahl
  stehen. Mindestens einen auswählen. Die Optionen des Dropdown-Helfers
  werden damit synchron gehalten.
- **Schedule helper**: dein bestehender Nacht-Schedule.
- **Preset helper for the next morning**: `input_select.bt_night_mode_next_preset`
- **Morning time helper**: `input_datetime.bt_night_mode_morning_time`
- **Night mode active helper**: `input_boolean.bt_night_mode_active`
- **Fallback morning time**: die Endzeit deines Nacht-Schedules (z. B.
  `06:00:00`). Sie wird verwendet, wenn Home Assistant die Endzeit des
  Schedules nicht sauber liefert (siehe unten).
- **Also switch off thermostats** / **Also switch Away thermostats**: wie
  bisher.

## 3. Dashboard-Karte

Als Karte auf der Übersicht einfügen (Raw-Konfiguration). Der erste Eintrag ist
dein bestehender Sensor, der den **aktuellen** Modus zeigt (oder `gemischt`);
das Dropdown darunter ist der **Plan für den Morgen** und darf davon abweichen:

```yaml
type: entities
title: Heizung – nächster Morgen
icon: mdi:weather-night
entities:
  - entity: sensor.thermostat_preset   # dein bestehender Sensor, ID ggf. anpassen
    name: Aktueller Modus
  - entity: input_select.bt_night_mode_next_preset
    name: Morgen
  - entity: input_datetime.bt_night_mode_morning_time
    name: Heizung an um
  - entity: input_boolean.bt_night_mode_active
    name: Nachtmodus läuft
    secondary_info: last-changed
```

Die letzte Zeile ist optional. Sie zeigt nur, ob die Automatik gerade auf den
Morgen wartet.

### Warum zusätzlich ein Dropdown?

Ein Template-Sensor ist **schreibgeschützt**. Er kann den aktuellen Zustand
anzeigen, aber keine Auswahl für den nächsten Morgen speichern. Deshalb bleibt
das `input_select` der veränderbare Plan. Der Sensor und das Dropdown ergänzen
sich:

- **Aktueller Modus** (Sensor): was die Thermostate gerade machen, inklusive
  `gemischt`, wenn sie unterschiedlich sind.
- **Morgen** (Dropdown): was am Morgen angewendet werden soll.

Die Blueprint befüllt das Dropdown beim Start des Nachtmodus automatisch mit dem
häufigsten aktuellen Modus – also im Normalfall mit demselben Wert, den auch
dein Sensor zeigt. Bei `gemischt` gewinnt der häufigste Modus.

Damit die Anzeige zum Automation-Ziel passt, sollte der Sensor dieselben
Thermostate erfassen wie die Blueprint. Dein Sensor nutzt dafür das Label
`Thermostate`; wähle in der Blueprint also am besten dieselbe Gruppe (Label
oder dieselben Geräte/Entitäten).

## Verhalten

### Beim Start des Nachtmodus

1. Die Optionen des Dropdowns werden mit der Auswahl „Presets for the morning
   plan“ synchronisiert. Ist die Liste leer, wird sie nicht angefasst.
2. Das Preset aller Thermostate wird gelesen. Der häufigste Modus wird in das
   Dropdown geschrieben, damit du siehst, was am Morgen wiederhergestellt
   würde. Ein Thermostat, das bereits im Nacht-Preset ist, wird als `none`
   gemerkt.
3. Die Uhrzeit für den Morgen wird aus dem nächsten Schedule-Ereignis
   übernommen. Ist das kein brauchbarer Wert (siehe unten), wird die
   Fallback-Uhrzeit verwendet. Hast du die Uhrzeit seit dem letzten Morgen
   von Hand geändert, bleibt deine Einstellung stehen.
4. Die Thermostate werden auf das gewählte **Night preset** geschaltet.
   `away`- und ausgeschaltete Thermostate werden je nach Option ausgelassen.
   Thermostate, die den Modus nicht anbieten, werden übersprungen.
5. Der interne Schalter wird eingeschaltet.

Wenn du das Dropdown oder die Uhrzeit **vor** dem Start des Nachtmodus
änderst, bleibt deine Auswahl erhalten. Die Automatik füllt das Dropdown dann
nicht neu.

### Am Morgen

Zur eingestellten Uhrzeit wird das gewählte Preset auf alle passenden
Thermostate angewendet. `away`-Thermostate werden dabei bewusst mit
einbezogen: Genau so wird aus „abwesend“ am nächsten Morgen wieder „zu Hause“.
Danach wird der interne Schalter ausgeschaltet, sodass die Uhrzeit am nächsten
Tag nicht erneut auslöst.

Du kannst den Modus und die Uhrzeit also jederzeit – auch noch mitten in der
Nacht – ändern. Die Änderung gilt für den nächsten Morgen.

## Hinweise und Grenzen

- **Uhrzeit-Helfer muss „nur Uhrzeit“ sein.** Ein Helfer mit Datum würde nur
  einmal an diesem Datum auslösen.
- **Schedules über Mitternacht:** Home Assistant meldet als nächstes Ereignis
  oft `00:00` statt der echten Endzeit (z. B. `06:00`). Die Blueprint erkennt
  das und nimmt dann die konfigurierte Fallback-Uhrzeit. Diese kannst du im
  Blueprint einmal auf deine übliche Aufstehzeit setzen; ändern kannst du sie
  danach jederzeit auf dem Dashboard.
- **Presets werden gefiltert.** Die Blueprint setzt nur Presets, die das
  jeweilige Thermostat laut `preset_modes` anbietet. Night preset und
  Morgen-Liste wählst du bei der Erstellung der Automatisierung. Solange
  mindestens ein Morgen-Preset ausgewählt ist, bleibt das Dropdown immer
  gültig; eine leere Morgen-Liste führt dazu, dass morgens nichts gesetzt
  wird.
- **Änderungen an der Morgen-Liste** werden beim nächsten Start des
  Nachtmodus in das Dropdown übernommen. Vorher bleibt die alte Auswahl
  sichtbar.
- **Mehrere Thermostate teilen sich einen Modus.** Das war die gewünschte
  Vereinfachung. Wenn ein Thermostat den gewählten Modus nicht unterstützt,
  wird es ausgelassen.
- **Label als Ziel:** Die Blueprint löst ein Label auf Entitäten auf, die das
  Label direkt tragen, auf Entitäten von Geräten mit dem Label und auf
  Entitäten in Bereichen mit dem Label. Damit funktioniert dieselbe
  Label-Gruppe wie in deinem Script (`label_id: thermostat`) und deinem
  Sensor (`label_devices('Thermostate')`).
- **Neustart von Home Assistant:** Der interne Schalter und die Helfer werden
  wiederhergestellt. Ein Neustart während der Nacht (vor der Morgen-Uhrzeit)
  unterbricht die Wiederherstellung am Morgen daher nicht. Ein Neustart genau
  nach der Morgen-Uhrzeit holt den Lauf nicht automatisch nach.
- **Erste Nacht:** Falls das Dropdown noch nie von dir geändert wurde, füllt
  es sich beim ersten Start des Nachtmodus automatisch. Falls es einen
  ungültigen Wert enthält, wird es ebenfalls automatisch gefüllt.
