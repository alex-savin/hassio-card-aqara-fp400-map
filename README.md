# Aqara FP400 Map Card

A Home Assistant dashboard card for the Aqara FP400 presence multi-sensor on Zigbee2MQTT. It draws one sensor on a
map of its room: the area it monitors, its entrance and interference cells, its own detection zones, software zones,
and the people it tracks, each with a short trail. Admins can also edit the zones and areas, mark a
target's spot as interference, and change the sensor's settings, all from the card. The map zooms and pans.

- Live positions of every tracked target, with the sensor's zone it is in
- The monitored area, entrances and interference cells, drawn and edited on the sensor's 50 cm grid
- The sensor's own zones (up to 8) with occupancy and people count: create, reshape and delete them on the map
- A colour per zone, on the map and in the zone list. Zones 9 to 16 (software zones only) are neutral and
  told apart by their names. Tracked people are neutral dots with their number
- Software zones (rectangles Zigbee2MQTT checks the positions against, kept in the device's `software_zones` option),
  drawn and edited the same way
- A popover on each dot: mark its spot as interference (for a ghost that keeps coming back)
- A settings panel for the sensor's options and spatial learning
- On a card at least 880 px wide the lists, the editor and the settings stand beside the map, otherwise below it
- An optional room outline with doors, windows and furniture, turned and mirrored to match your floor plan
- Light and dark themes; a reduced, read-only view for users who are not admins

## Requirements

- Home Assistant with the MQTT integration, and Zigbee2MQTT on the same broker.
- FP400 support in Zigbee2MQTT. It comes with zigbee-herdsman-converters: the device itself
  ([Koenkk/zigbee-herdsman-converters#13812](https://github.com/Koenkk/zigbee-herdsman-converters/pull/13812): presence,
  light, people count, activity, settings), target positions
  ([#13836](https://github.com/Koenkk/zigbee-herdsman-converters/pull/13836)) and the sensor's own zones
  ([#13890](https://github.com/Koenkk/zigbee-herdsman-converters/pull/13890)) are in Zigbee2MQTT 2.14.4. Software zones
  ([#14032](https://github.com/Koenkk/zigbee-herdsman-converters/pull/14032), converters 26.141.0) come with the
  Zigbee2MQTT release after it. Card 0.7.0 reads software zones as #14032 keeps them (the `software_zones` option);
  0.6.0 read them as earlier test builds of the converter kept them (`software_zone_N_config`).

The card draws what the converter publishes and leaves out the rest, so parts of the map stay empty until the
converter has them and the matching device options are on in Zigbee2MQTT:

| On the map | Needs |
|---|---|
| Dots, trails, the popover | the device's `tracking` option |
| The sensor's own zones | nothing more (the converter always reads them) |
| Software zones | rectangles in the device's `software_zones` option (drawn in the card's editor, or set in Zigbee2MQTT) |

## Install

### HACS

1. HACS → ⋮ → **Custom repositories**: add `https://github.com/alex-savin/hassio-card-aqara-fp400-map` as type
   **Dashboard**.
2. Install **Aqara FP400 Map Card**. HACS adds the dashboard resource.
3. Reload the browser and add the card (see Configuration).

### Manually

1. Copy `fp400-map-card.js` to `/config/www/`.
2. Add the dashboard resource `/local/fp400-map-card.js?v=0.9.0` (type: JavaScript module). Change `?v=` on every
   update: browsers cache `/local/` files for a month.
3. Add the card.

The card's footnote ends with its version (`Card 0.9.0.`). If it shows an older one, the browser still has the old
file: reload the page (Companion app: Settings → Companion app → Debugging → Reset frontend cache).

## Configuration

```yaml
type: custom:fp400-map-card
topic: zigbee2mqtt/fp400_lounge           # the device's Zigbee2MQTT topic (live view)
entity_prefix: fp400_lounge               # optional; defaults to the last part of the topic (reduced view)
title: Lounge                             # optional
rotation: 180                             # optional; degrees clockwise, turns the whole map (default 0)
mirror: false                             # optional; flips x before turning
zones: {1: Table, 2: Sofa, 3: Armchair}   # optional; names of the sensor's zones (default "Zone N")
software_zones: {1: Dining}               # optional; names of the software zones (default "Software zone N")
trail_seconds: 15                         # optional; 0 turns trails off (max 120)
stale_seconds: 30                         # optional; dots go hollow when nothing arrived for this long
refresh_on_open: true                     # optional; see "Opening the card in an empty room"
zone_editor: true                         # optional; false hides the editor, settings and dot popover
base_topic: zigbee2mqtt                   # optional; Zigbee2MQTT's base topic, default the topic's first part
entities:                                 # optional; override any derived entity id
  targets: sensor.lounge_targets
room:                                     # optional; the room in the sensor's frame, in mm
  outline_mm: [[x, y], ...]               # the wall line, closed automatically
  features:                               # door | opening | window | glass | wall | furniture | fixture
    - {type: furniture, name: Table, points_mm: [[x, y], ...], label: true}
```

`examples/` holds two complete cards for made-up rooms: `lounge.json` (a wall-mounted sensor with three zones) and
`study.json` (a sensor in a corner, its room turned square with `rotation: -45`).

**The frame.** Everything is in the sensor's own coordinates: x across (negative to the sensor's left; the grid's
column 0 is x = +350..+400 cm), y = distance out from the sensor. Targets come in cm, the room in mm. `mirror` and
`rotation` turn the result for display; labels stay upright. Both belong to the card, not the device, so each card of a
sensor can turn its map its own way. Without a room outline the map frames the monitored area; a sensor whose
`installation_mode` is `ceiling` is framed 6 m all around instead, since it sees on every side (y can be negative). With
an outline, the room is framed. The sensor's symbol sits at the origin, or in the grid's corner (x = ±400 cm) when the
sensor's **Wall position** is a corner: it then reports along the walls. The left corner was measured on a sensor;
the right one is taken as its mirror.

`title`, `topic`, `rotation` and `mirror` can also be set in the dashboard's card editor, with the preview beside
them. The other keys are YAML.

## Where the data comes from

| Viewer | Source | Shows |
|---|---|---|
| Admin user | The device's Zigbee2MQTT topic, through Home Assistant's websocket (`mqtt/subscribe`), and Zigbee2MQTT's retained `<base_topic>/bridge/info` for the device's options | Everything: all targets with their zone, masks, zone and software zone outlines |
| Anyone else, or no `topic`, or the subscription fails | The device's Home Assistant entities | Reduced view: positions from `targets`, masks, presence, counts, occupancy of the zones named in the card and of the software zones (no outlines). No editing |

Home Assistant only lets admin users listen to MQTT topics, which is why there are two views.

**Positions and the database.** In the live view, positions go from MQTT straight to the browser. They never become
Home Assistant states, so they never reach the recorder. Trails are kept in the browser's memory only and are gone on
reload. The reduced view reads `sensor.<prefix>_targets`, so exclude that entity from the recorder if positions
must not be stored. Home Assistant cuts its state at 255 characters, about six targets; the card then marks the report
partial.

```yaml
recorder:
  exclude:
    entity_globs:
      - sensor.<prefix>_targets*
```

**Entities used by the reduced view** (with `entity_prefix: dev`): `binary_sensor.dev_occupancy_1`,
`sensor.dev_human_count`, `sensor.dev_targets` (or `sensor.dev_targets_xy` from earlier test builds of the converter),
`text.dev_edge_mask_hex`, `text.dev_entry_exit_mask_hex`, `text.dev_interference_mask_hex`, per zone endpoint
(N = 3..10) `sensor.dev_zone_id_N` (the zone it carries), `binary_sensor.dev_occupancy_N` and `sensor.dev_human_count_N`,
per software zone (N = 1, 2, …) `binary_sensor.dev_software_zone_N_occupancy` and `sensor.dev_software_zone_N_count`,
`select.dev_installation_mode` and `select.dev_side_installation`. The zone list (`native_zones`) has no entity, so the
reduced view draws no zone outlines. Every zone endpoint answers, also those without a zone (firmware 63), so the
reduced view lists only the zones named in the card's `zones:`.

**Opening the card in an empty room.** A quiet sensor sends nothing, so if no message arrives within 4 s of opening,
the card asks Zigbee2MQTT for a fresh state once (`<topic>/get` `{"edge_mask_hex": ""}`, one Zigbee read of the
monitoring mask; at most once a minute per page). `refresh_on_open: false` turns this off.

## Editing (admins, live view)

**Edit zones and areas** (top right) opens the editor on the map; a second click closes it. Its first row picks the layer: **Zones**,
**Software zones** (once Zigbee2MQTT's `bridge/info` has brought the device's options), or one of the sensor's three
areas.

Hiding the editor from non-admins is a convenience, not a lock: Home Assistant lets any user call `mqtt.publish`.
`zone_editor: false` removes every write from the card: the editor, the settings panel and the dot popover.

### Areas

- **Monitored area**: the cells the sensor watches; it ignores everything outside, such as people behind a wall. The
  sensor stores the opposite (the ignored cells, `edge_mask_hex`); the card draws and edits the watched cells and inverts
  on save. **Fit to room** picks the cells at least half inside the room outline. An empty monitored area cannot be
  saved, and a zone partly outside it is warned about. With a room outline, monitored cells beyond the map are not
  drawn and cannot be tapped; the editor says how many there are and offers **Remove them**.
- **Entrances** (`entry_exit_mask_hex`): doorways, where the sensor picks up and drops people faster.
- **Interference** (`interference_mask_hex`): things that move by themselves (a fan, a curtain); the sensor ignores
  movement there.
- While an area is edited its normal drawing is hidden and the draft is shown instead. **Save** writes the whole mask;
  the converter reads it back, and the card counts the write as done when the published mask equals the draft.

### Zones

- Pick a zone, or **+ New zone** (the lowest free number, up to 8).
- Tap a cell to add or remove it; drag to fill or clear a rectangle (starting on a drawn cell clears). The map keeps
  showing people, so you can stand where a zone should go and see your dot.
- **Create zone** / **Save zone** sends `native_zone` `{zone_id, mask_hex}` to `<topic>/set`; **Delete zone** sends
  `native_zone_remove`. Sensitivity and absence timeout are written as soon as they change, to the endpoint N that
  carries the zone (`presence_sensitivity_N`, `absence_timeout_N`; `zone_id_N` tells which). A new zone's settings can be
  changed once the sensor has reported its endpoint, within a minute.
- A write counts as done only when the sensor's own zone list (or the setting) comes back with the new value. Zigbee2MQTT
  publishes a few intermediate states first, so the card waits for the exact cells. If Zigbee2MQTT logs an error for the
  device meanwhile (`<base_topic>/bridge/logging`, error level), the card shows it; after 20 s without either it says so.
- Warnings, not blocks: cells shared with another zone, and cells outside the monitored area. The sensor accepts both
  (firmware 63); how it counts someone in a shared cell is untested.
- Reporting: the sensor pushes changes for five things: room presence, the light, and three zones. The converter gives
  the zones the sensor has those three entries again after a zone is created or removed (also in the Aqara app); from a
  4th zone on, the extra zones are read once a minute. The dots show every zone straight away, since each target carries
  its zone.
- Zone names are not stored on the sensor: name the zones in the card's `zones:`.
- The editor needs the sensor's zone list (`native_zones`). Zigbee2MQTT reads it on its first poll and after each
  change; if a message comes without it, the card reads it once (`<topic>/get` `{"native_zones": ""}`, at most once a
  minute per page). A sensor without zones answers `[]`. Until the list is known, the **Zones** layer stays closed, so a
  new zone can never overwrite one the card does not know about.
- Ember coordinators: from two zones on the list takes more than one frame, and Ember passes on only the first
  ([Koenkk/zigbee-herdsman#1886](https://github.com/Koenkk/zigbee-herdsman/issues/1886)), so the list never arrives and
  the **Zones** layer stays closed. Occupancy and counts of the named zones still show.

### Software zones

Software zones are rectangles that Zigbee2MQTT checks the tracked positions against; the sensor knows nothing of them.
They live in the device's `software_zones` option, a list of `{x_min, x_max, y_min, y_max}` in cm in the sensor's frame.
Zone N is entry N of the list, and the converter publishes `software_zone_N_occupancy` and `software_zone_N_count`
(a target counts when `x_min ≤ x < x_max` and `y_min ≤ y < y_max`). The option is not part of the device's state: the
card reads it from Zigbee2MQTT's retained `<base_topic>/bridge/info`, which Zigbee2MQTT publishes again after every
change, so a change made in Zigbee2MQTT's own frontend shows at once.

- Pick a zone, or **+ New** (added at the end of the list; the card handles up to 16). Drag a rectangle on the map to
  place it, in 10 cm steps; it is drawn in the sensor's frame, so with a turned map it shows turned too.
- **Create zone** / **Save zone** writes the whole list to `<base_topic>/bridge/request/device/options`
  (`{"id": "<device>", "options": {"software_zones": [...]}, "transaction": "<id>"}`), with the other zones as
  Zigbee2MQTT holds them. Zigbee2MQTT's answer on `bridge/response/device/options` (same transaction) confirms it, or
  its error is shown; nothing within 20 s ends in a timeout message.
- **Delete zone** writes the list without it. The zones after it move up one number, and so do their Home Assistant
  entities; the card asks first and says so.
- Names are not stored in Zigbee2MQTT: name the zones in the card's `software_zones:` by number. They stay with the
  numbers, so rename them after deleting a zone in the middle.
- An entry the card cannot draw (a bound missing, or min not below max) is still listed and keeps its number; open it
  in the editor and draw a rectangle to replace it.
- On the map a software zone is a thin solid outline with a rounded name tag; while someone is in it the zone is shaded
  and the tag turns solid, with the count.
- Reduced view: `binary_sensor.<prefix>_software_zone_N_occupancy` and `sensor.<prefix>_software_zone_N_count`, listed
  with their counts; there are no rectangles to draw.

### A dot's popover

In the live view, clicking a dot (not while editing) opens a popover next to it. Clicking anywhere else, or Escape,
closes it.

- **Ignore this spot** opens the Interference layer with the 2 × 2 cells around the dot (the 1 × 1 m block centred on
  the nearest grid corner) added to the draft. Nothing is written until **Save**.

### Settings

**Settings** (top right, next to **Edit zones and areas**) opens a panel with the device's options. Each change is written at once
(`<topic>/set`), one at a time, and counts as done when the device's state reports the new value; errors show as in the
editor. Only settings whose key is in the device's state are shown:

| Section | Settings |
|---|---|
| Detection | `presence_sensitivity` (low/medium/high), `absence_timeout` (0-300 s), `proximity_distance` (far/medium/near), `detection_direction` (omnidirectional/left_right), `coordinate_reverse` (disabled/enabled/auto), `human_count_enabled` |
| AI | `ai_high_precision`, `ai_adaptive_sensitivity`, `ai_entry_exit_recognition`, `ai_interference_recognition` (ON/OFF) |
| Mounting | `installation_mode` (wall/ceiling), `side_installation` (wall/left_corner/right_corner), `installation_height` (mm) |
| Map | `forget_still_targets` (0-240 min, 0 = off; earlier test builds of the converter only) |

**Learn the empty room** sends `{"spatial_learning": "start"}` (after a confirmation: the room must be empty). The
converter publishes no progress, so the start counts as sent when Zigbee2MQTT logs no error within 5 s.
`restore_status` / `restore_error` (earlier test builds of the converter only) are shown read-only when the device
publishes them.

### Zoom and pan

Ctrl or ⌘ with the mouse wheel (or a trackpad pinch) zooms about the pointer, up to 8×; on a touch screen, pinch with
two fingers. A plain wheel scrolls the page past the whole map, and zooms once it is zoomed in. While zoomed in, drag to
pan (in the editor dragging draws, so pan there with a pinch or the middle mouse button). Double-click the map or press
**Fit** (top right while zoomed) to see the whole map again. Text and dots keep their size on screen. On phones a
one-finger drag scrolls the page until the map is zoomed in.

## Tests

```sh
node --test tests/*.test.mjs                          # unit tests, no dependencies
python3 -m http.server 8765 --bind 127.0.0.1          # then open:
# http://127.0.0.1:8765/tests/harness.html?frame=195  four cards (admin/non-admin, light/dark) fed the fixture messages
# add &scenario=NAME to drive the card with pointer events against a fake Zigbee2MQTT; results under the cards
```

| Scenario (with `&frame=60`) | Checks |
|---|---|
| `edit` | the sensor's zones: create, reshape, settings, errors, delete |
| `areas` | monitored area, entrances, interference |
| `zones` (with `&config=study&fixtures=no-zones&frame=6`) | a sensor that never had a zone |
| `software` | software zones: draw, create, change, errors, delete, renumbering, a change made elsewhere, reduced view |
| `settings` | the settings panel, room learning, restore status |
| `dot` | the dot popover: ignore this spot, no forget |
| `view` | wheel, drag, pinch, double-click, Fit, ceiling framing, a leftover `map_rotation` ignored |
| `reduced` | the reduced view reading positions from the `targets` entity (Python text, cut at 255 characters) |

`&software=1` makes the fake Zigbee2MQTT publish `bridge/info` with the device's options (no software zones; `=demo`
adds two); `&stay=software|settings|pop|zoom|ceiling`
leaves that view open after its scenario, for a screenshot.

Headless: `chrome --headless=new --user-data-dir=<fresh dir> --virtual-time-budget=60000 --dump-dom "<harness URL>"`
prints the PASS/FAIL lines in `<pre id="result">` (a fresh profile, or Chrome may run a cached copy of the card).

The fixtures are made up: `node tests/make-fixtures.mjs` writes `tests/fixtures/payloads.json` (400 messages from the
lounge: people walking in, sitting at the table, on the sofa and in the armchair, and leaving), `tests/fixtures/no-zones.json`
(40 messages from the study's sensor, which never had a zone) and the two example rooms, the same every time. The grid
layout they use, column 0 at x = +350..+400 cm, was checked against a real FP400: every target it reported inside one
of its zones fell in that zone's cells, while a mirrored grid did not match.

## Support

If this card is useful to you, you can support its development through
[GitHub Sponsors](https://github.com/sponsors/alex-savin).

## License

MIT — see [LICENSE](LICENSE).
