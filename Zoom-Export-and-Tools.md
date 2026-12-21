# Zoom, Export and Tools

## Jump to

- [🔍 Brush Zoom](#-brush-zoom)
- [📍 Crosshair Pins](#-crosshair-pins)
- [🔽 Drill Down](#-drill-down)
- [🖥️ Fullscreen](#-fullscreen)
- [📥 PNG / CSV Export](#-png--csv-export)
- [📌 Annotations](#-annotations)
- [🙈 Auto Hide Entities](#-auto-hide-entities)

<details>
<summary><strong>🔍 Brush Zoom</strong></summary>
<a id="-brush-zoom"></a>

Click and drag on any Timeline mode graph to zoom into a specific time range. It is on by default; `brush_zoom: false` switches it off.

![Brush Zoom Example](https://raw.githubusercontent.com/cataseven/Statistics-Graph-Chart-Card/main/images/brush.gif)

### How it works

1. **Click and drag** horizontally — a blue selection overlay appears with formatted timestamps at both edges
2. **Release** — the graph zooms into the selected range: the Y axis and grid rescale to the data in view, the legend statistics (`show_in_legend` — Min, Avg, Max, Sum, Last) are recalculated from the points inside that range, and `show_extrema` labels move to the lowest and highest point in view. The state row and the legend's `live` value are not range statistics: they keep showing the whole-period figure and the current state
3. **Step back** — double-click the graph (double-tap on mobile) to step back one zoom level (see [Zoom History](#zoom-history-new-in-v325)). Keep double-clicking to unwind every level and return to the full window

**Key details:**

- **Instant zoom** — zooming never re-fetches data from Home Assistant; zoom and reset are immediate.
- **Y axis follows the zoom** — the Y axis rescales to the data visible in the zoomed range, so small variations that looked flat in the full window become readable. Hard bounds (`lower_bound` / `upper_bound`), limits (`"!100"`) and `min_bound_range` still win, and double-clicking (double-tapping) back to the full window restores the full axis
- **Progressive zoom** — zoom again within an already-zoomed view to drill deeper into spikes or anomalies
- **Touch support** — works on mobile: long-press, then drag to select; once zoomed, a one-finger drag pans the window *(v4.03)* — with a mouse, **Shift + drag** *(v4.09)*; see [Mouse & Touch Behavior](#mouse--touch-behavior)
- **Minimum 15px selection** — prevents accidental zoom from regular clicks or taps
- **Time formatting** — selection labels show the date and the time, for example *10/12 11:00*
- **Interval picker aware** — changing the time range via the interval picker resets any active zoom and fetches fresh data


### Zoom Buttons *(new in v4.04)*

`show_zoom_buttons: true` puts three small buttons in the top-right corner of the plot — **reset**, **zoom out**, **zoom in**, in that order — beside the download icon and the fullscreen button when those are on.

```yaml
type: custom:statistics-graph-chart-card
show_zoom_buttons: true
hours_to_show: 168
entities:
  - entity: sensor.power
```

- **One press = 2×** — zoom in halves the visible range around its centre, zoom out doubles it. Zoom in greys out at a one-minute window; zoom out greys out at the card's full window and never goes past it
- **Reset appears only when there is something to reset** — once you have zoomed or drilled in. One press returns the chart to its full window, clearing the zoom **and** every [Drill Down](#-drill-down) level at once
- **No long press needed** — the buttons work with `brush_zoom: false`, which is the whole point on touch screens where the brush waits for a 600 ms hold. A press on the bar never starts a brush or a drill
- **Zoom in adds a history step** — double-click or double-tap steps back out of it like any other zoom level
- **Grouped cards follow** through [Zoom Sync](Multi-Card-Sync#-zoom-sync), exactly as a brush zoom does — including the reset
- **Timeline mode only**, off by default. Hidden in sparkline mode, on controller cards, and on cards narrower than about 200 px where there is no room for them
- Editor: Overlay tab → **Zoom Buttons**, directly under **Drill Down**

> **Zooming is a view transform.** The buttons spread the points the card already fetched and never ask Home Assistant for finer data. Use [Drill Down](#-drill-down) when you want the card to re-read history at a finer resolution.

### Pinch Zoom (touch) *(new in v3.25)*

On touch devices, a **two-finger pinch** zooms the timeline directly — no long press needed:

- **Spread two fingers** to zoom in — the view scales **live** around the midpoint of the gesture while the fingers move
- **Bring them together** to zoom back out — zooming all the way out returns to the full window
- **Any pinch angle works** *(improved in v3.26)* — the gesture measures the true 2D distance between the fingers, so vertical and diagonal pinches (thumb below, index above — the most natural grip) zoom just like horizontal ones
- **Amplified response** *(improved in v3.26)* — zoom follows an amplified (squared) curve, so a small real-world pinch zooms meaningfully instead of barely moving the window; pinching inward zooms out just as strongly
- **The Y axis rescales too** — just like the brush, the pinched-in window drives the Y axis from its visible data; hard bounds and `min_bound_range` still win, and zooming back out to the full window restores the full axis
- **Double-tap** still steps back one zoom level at a time — see [Zoom History](#zoom-history-new-in-v325) below
- Available whenever the drag brush is — the same gate applies (Timeline mode, brush zoom not disabled)
- Works with cross-card [Zoom Sync](Multi-Card-Sync#-zoom-sync): the final window is broadcast **once at gesture end**, not continuously during the pinch

### Zoom History *(new in v3.25)*

Every committed zoom — a released brush selection or a finished pinch — pushes the previous window onto a **history stack** (up to 20 levels):

- **Double-click** (mouse) or **double-tap** (touch) steps **back one level** at a time
- With an empty stack, double-click shows the full window
- The stack resets whenever the data window itself refreshes — date/interval picker changes, the live window sliding forward, or a polling refresh

> **Changed in v3.25:** double-click used to reset the zoom completely in one go. It now steps back one level at a time, so you can retrace a deep zoom instead of losing it all at once. Double-click repeatedly to unwind every level.

No new YAML options — pinch zoom and zoom history are part of the standard brush zoom behavior.

### Mouse & Touch Behavior

**Mouse (desktop)**

- **Hover** — the tooltip follows the pointer; leaving the graph hides it.
- **Click** with `crosshair: true` — pins the crosshair at that time and the tooltip stays (see [Crosshair Pins](#-crosshair-pins)). With `crosshair_pins: 2` a second click places pin **B**. Once all pins are placed, a click on empty graph area clears them.
- **Press on a pin line** (within about 12 px) **and drag** — moves the pin; no brush zoom starts.
- **Press and drag on empty area** — brush zoom (a drag shorter than 15 px does nothing). The mouse may leave the graph while you drag: the selection stops at the edge, and the zoom happens when you release the button *(v2026.12.2)*.
- **Double-click** — steps back one zoom level, or drills up when not zoomed. It also undoes whatever its first click did to the pins.
- **Right and middle click** — ignored.
- `drill_down: true` — a single click drills down. With `crosshair` on, the click places a pin instead, so combine drill-down with `crosshair: false`.
- **Shift + drag** on a zoomed graph *(v4.09)* — slides the window left or right, keeping its length and stopping at the loaded data, like the one-finger pan on touch; only the sideways movement counts. Zoom Sync cards receive the new window once, on release, and the pan adds no zoom level, so a double-click still steps back through the levels you brushed. Without Shift a drag is still a brush, and on a graph that is not zoomed Shift + drag is a brush too. On a zoomed graph a Shift + click does not drill down — a plain click still does. Wheel and scroll mode are unchanged.
- Touch-screen Windows devices follow the touch rules below.

**Touch (phones, tablets)**

Touch gestures separate tooltip exploration from brush zoom:

| Gesture | Action |
|---|---|
| **Tap** | Tooltip appears instantly with crosshair and values. With `crosshair: true` it pins the crosshair instead and the tooltip stays after the finger lifts |
| **Quick slide** | Tooltip follows the finger across the graph; while a pin is in view the finger no longer moves it |
| **Touch a pin line and drag** | Moves the pin; the page does not scroll meanwhile |
| **Hold on bar** | Tooltip + bar highlight stay visible as long as the finger is held |
| **Long press (600ms) + drag** | Brush zoom selection starts (on a pin line it drags the pin instead) |
| **Two-finger pinch** | Zooms the timeline live around the gesture midpoint — any finger angle, amplified response curve |
| **Double-tap** | Steps back one zoom level; full window once the history is empty. Undoes whatever its first tap did to the pins |
| **One-finger drag while zoomed** | Pans the zoomed window left or right, keeping its length and stopping at the loaded data; the released position is broadcast to Zoom Sync cards once at the end. A mostly vertical drag scrolls the page |
| **Lift finger** | Tooltip and highlights clear — unless a pin holds them |

Holding still for 600ms prepares zoom but does not activate it — zoom only starts when the finger moves. This prevents the tooltip from disappearing while exploring a single data point. In scroll mode (`max_visible_interval`) a horizontal drag scrolls the chart natively; the pan gesture only applies to a brush or pinch zoom.

</details>

<details>
<summary><strong>📍 Crosshair Pins</strong></summary>
<a id="-crosshair-pins"></a>

A hover tooltip is gone the moment your finger leaves the screen. With `crosshair: true` a tap (or click) **pins** a crosshair at that time: the tooltip stays on screen, the pin can be dragged along the graph, and once all pins are placed a tap on empty graph area clears them.

```yaml
type: custom:statistics-graph-chart-card
crosshair: true
crosshair_pins: 2          # 1 (default) or 2
crosshair_delta: true      # default: Δ rows when two pins are placed
crosshair_legend: true     # optional: pinned values next to the legend entries
entities:
  - entity: sensor.energy_today
  - entity: sensor.power
```

- **One pin** — the tooltip shows the values at the pinned time and stays put; hovering or sliding elsewhere no longer moves it. Drag the pin line to move it.
- **Two pins** (`crosshair_pins: 2`) — the second tap adds pin **B**. The tooltip header becomes *A → B* with the time span between them, every series shows *value A → value B*, and with `crosshair_delta` a **Δ** row gives the change as a value and a percentage (green up, red down). With more than one numeric series a *Total A → B* row is added. For a cumulative meter that delta is the consumption between the two points. Series that show state labels instead of numbers get no Δ. When a zoom or pan leaves one pin outside the view, that side reads "—" until it is back in view.
- **Legend readout** (`crosshair_legend: true`) — the same values appear next to each legend entry, coloured by trend when two pins are set.
- **Sync** — the pinned time is broadcast through Tooltip Sync, so synced cards show their tooltip at that time; a card with its own pins ignores incoming hover updates.
- Pins are session state: they are not saved, they clear when the card leaves the page, and they are not part of PNG exports. A pin outside the visible window is kept and reappears when the window covers it again; while no pin is in view the hover tooltip works as usual.
- While `crosshair` is on, a tap is taken by the pin, so `drill_down` does not fire on tap (double-click still drills up). Double-tap and double-click undo what their first tap did to the pins.

**Editor:** Overlay tab → Tooltip → **Crosshair Pins**, then **Pins**, **Pin Delta** and **Pins in Legend**.

| Option | Type | Default | Description |
|---|---|---|---|
| `crosshair` | boolean | `false` | Tap or click pins the crosshair; tooltip stays; drag the pin; tap empty area to clear when all pins are placed |
| `crosshair_pins` | number | `1` | `1` or `2` (A → B comparison with a Total A → B row) |
| `crosshair_delta` | boolean | `true` | Δ row per series and Δ in the Total row when two pins are set |
| `crosshair_legend` | boolean | `false` | Show the pinned values next to each legend entry |

</details>

<details>
<summary><strong>🔽 Drill Down</strong> <em>(new in v3.33)</em></summary>
<a id="-drill-down"></a>

Brush zoom magnifies the points you already have. **Drill down** goes and gets more: click a single bucket and the card reloads the chart for just that period, re-reading history at the finer resolution that shorter window allows.

```yaml
type: custom:statistics-graph-chart-card
drill_down: true
entities:
  - entity: sensor.power
```

### How it works

1. **Click a bucket** — a single click on the graph, no dragging. The card takes the period under the cursor and makes it the whole chart
2. **Keep going** — click again inside the new view to go one level deeper
3. **Step back** — double-click steps out one level at a time, the same gesture that unwinds a brush zoom

**Key details:**

- **This refetches** — unlike zooming, the card re-reads history for the narrower window, so it shows detail that was never in the original chart. Expect a brief load, not an instant redraw
- **Requires Brush Zooming** — drill down shares the click handler with the brush. With `brush_zoom: false` the toggle stays visible in the editor but clicking does nothing
- **One-minute floor** — a bucket shorter than a minute will not drill further
- **Already a single bucket** — clicking a bucket that fills the view does nothing, and clicking empty space does nothing
- **20 levels** — the way back holds 20 steps; deeper than that and the oldest step is dropped
- **Picking a new period resets it** — any date picker change (mode buttons, arrows, presets, a calendar day, *Now*) or interval picker change drops every drill level and returns you to that period. A synced change arriving from another card does the same. You never end up looking at a drilled slice of a range you have since moved away from
- **Timeline only**, off by default. The toggle sits next to **Brush Zooming** in the editor's Overlay tab

> **Sharing the double-click:** if you brush-zoomed after drilling, double-click unwinds the brush zoom levels first, then starts stepping out of the drill levels.

With [Zoom Sync](Multi-Card-Sync#-zoom-sync) on, each drill step broadcasts its window to the other cards in the group, which follow along by narrowing to the same range.

</details>

<details>
<summary><strong>🖥️ Fullscreen</strong></summary>
<a id="-fullscreen"></a>

`fullscreen_button: true` *(v2026.12.1)* adds a small button to the top-right corner of the card, beside the download icon if there is one. It shows the card in the full browser window, on phones and tablets too; the same button or the Esc key closes it.

```yaml
type: custom:statistics-graph-chart-card
card_header: Consumption
fullscreen_button: true
entities:
  - entity: sensor.washing_machine_power
  - entity: sensor.dishwasher_power
```

- **It is the same card** — date picker, zoom, legend, tooltip and export menu work as usual, and what you zoom or hide in the full window stays when you close it
- **The chart gets the room** — it fills the window whatever its `height` in the dashboard, the state rows stand side by side, and long lists scroll on their own
- **A larger picture** — with `show_export: true`, the PNG you download from there is as large as the window
- A tap that opens a Home Assistant dialog or page (More Info, a `tap_action`) closes the full window first
- Works in every chart mode, hidden in sparkline mode
- `fullscreen_button` accepts `{{ }}` templates — see [Template Toggles](Templates#-template-toggles-boolean-templates)

### Editor

Chart Settings → Chart → Visual Options → **Fullscreen Button**.

</details>

<details>
<summary><strong>📥 PNG / CSV Export</strong></summary>
<a id="-png--csv-export"></a>

Card-level `show_export: true` overlays a small download icon on the top-right of the card. Clicking it opens a menu — **Download PNG (Chart)** / **Download PNG (Card)** / **Download CSV** — and the menu closes on any outside click.

```yaml
type: custom:statistics-graph-chart-card
card_header: Energy Overview
show_export: true
entities:
  - entity: sensor.energy_consumption
```


### PNG

- **Download PNG (Chart)** — a **2× resolution** snapshot of the current plot — crisp on high-DPI displays
- **Download PNG (Card)** — captures the **entire card** exactly as rendered: header, chart, state row, and legend included
- Works in **all chart modes**: canvas-rendered modes (Pie, Heatmap, Ranking, …) are copied directly, and the SVG timeline is serialized with the correct axis-label styling and the card background color, so the file looks exactly like the card
- When the active theme paints the card with an **external background image**, the Card capture falls back to the Chart export — browsers block capturing images that come from another server.

### CSV

- **Wide format** — the first column is `time` (ISO 8601, UTC), followed by one column per **visible** series; series hidden via the legend are excluded
- **UTF-8 with BOM** and **CRLF** row endings, with commas between the columns and a point in the numbers. In countries that write 21,5 with a comma, Excel expects a different file: set the two options below
- [Period Comparison](Time-History-and-Comparison#-period-comparison) ghosts export as their own suffixed columns, with timestamps shifted into the current window so they align with the main series
- Candlestick series export the bucket value only — no separate OHLC columns

**If Excel puts everything into one column** *(v2026.12.1)*, choose the separator and the decimal sign it expects, and the file opens with a double-click:

```yaml
show_export: true
csv_delimiter: ";"    # between the columns: "," (default), ";" or "tab"
csv_decimal: ","      # in the numbers: "." (default) or ","
```

> **Set Excel the same way.** Excel opens the file with its own separators, and this example needs `,` as the *Decimal separator* and `.` as the *Thousands separator*. Where people write 21,5 that is usually already so. If not, open *File → Options → Advanced* in Excel, clear *Use system separators* and enter the two signs. If Excel and the card don't match, everything lands in one column or the numbers come out wrong.

### Behavior

- **Export what you see** — if the chart is zoomed (brush or pinch), both the PNG and the CSV cover exactly the zoomed range
- Filenames combine the sanitized `card_header` with a timestamp, e.g. `Energy_Overview-20260715-1630.png` / `.csv`
- Hidden in sparkline mode
- `show_export` accepts `{{ }}` templates — see [Template Toggles](Templates#-template-toggles-boolean-templates)

### Editor

Chart Settings → Chart → Visual Options → **Show Export Button**. Once it is on, **CSV Separator** and **CSV Number Format** appear below the switches.

</details>

<details>
<summary><strong>📌 Annotations</strong></summary>
<a id="-annotations"></a>

Add reference lines, event markers, and highlight bands to the graph (Timeline mode only). Configure via the editor (Chart Settings → Overlay → Annotations) or YAML.

![Anno Example](https://raw.githubusercontent.com/cataseven/Statistics-Graph-Chart-Card/main/images/anno.png)
![Anno Example](https://raw.githubusercontent.com/cataseven/Statistics-Graph-Chart-Card/main/images/anno2.png)

```yaml
annotations:
  - type: threshold       # horizontal dashed line
    value: 22.5
    label: "Target"
    color: "#1D9E75"
  - type: threshold       # dynamic value from entity
    value: sensor.climate_setpoint
    label: "Setpoint"
    color: "#f39c12"
  - type: band            # horizontal shaded band
    value: 20
    value_end: 23
    label: "Comfort zone"
    color: "#1D9E75"
  - type: band            # dynamic band from entity attributes
    value: sensor.comfort.min_temp
    value_end: sensor.comfort.max_temp
    label: "Dynamic comfort"
    color: "#3498db"
  - type: event           # vertical marker at state transitions
    entity: binary_sensor.heating
    state: "on"
    label: "Heating on"
    color: "#D85A30"
  - type: span            # vertical band for active periods
    entity: binary_sensor.heating
    state: "on"
    color: "#D85A30"
```

| Type | Description |
|------|-------------|
| `threshold` | Horizontal dashed line at a fixed value, entity state, or entity attribute |
| `band` | Horizontal shaded band between `value` and `value_end`. Both accept numbers, entity IDs, or `entity.attribute` paths |
| `event` | Vertical marker — entity-driven (at each transition into a state or attribute value) or manual (fixed timestamp) |
| `span` | Vertical shaded band — entity-driven (duration in a specific state or attribute value) or manual (fixed start/end timestamps). With `under` it fills only the [area under a line](#area-under-a-line) *(v2026.12.3)* |

An entity-driven `span` stops at *now* *(v4.03)*: the current state is never shaded into the future, even with `show_full_period: true` (see [Show Full Period](Time-History-and-Comparison#-show-full-period)).

| Option | Applies to | Description |
|--------|-----------|-------------|
| `entity` | event, span | Entity whose history drives the annotation |
| `state` | event, span | The state to match — or, with `attribute`, the attribute value to match. Default: `on`. Numbers compare numerically, so `100` also matches `100.0` |
| `attribute` | event, span | Match one of the entity's attributes instead of its state, e.g. `percentage`. Dots reach nested attributes (`hvac_action`, `forecast.0.condition`) *(v4.03)* |
| `under` | span | *(v2026.12.3)* Fill only the area under the line of one entity, or part of its bars, instead of the full height of the chart. Takes the ID of an entity on this card, `entity.attribute`, the name shown on the card, or `true` for the first entity drawn. Default: none (full height). See [Area under a line](#area-under-a-line) |
| `fill_from` | span | *(v2026.12.4)* Where the color starts: `bottom` = at the lower edge of the chart, `zero` = at the zero line. Default: `zero` with `under`, otherwise `bottom`. See [Where the color starts](#where-the-color-starts) |
| `opacity` | All types | Prominence of the annotation (0–1) — fill for bands/spans, stroke for thresholds/events, **and its label** *(v3.32)*. Default: 0.15 for bands/spans, 0.5 for spans with `under` *(v2026.12.3)*, 1 for thresholds/events |
| `label_opacity` | All types | Opacity of the label only (0–1), overriding whatever `opacity` would give it. Default: none *(v3.32)* |
| `show_values` | threshold, band | Show numeric values alongside the label. Default: true |
| `label` | All types | Text label displayed on the annotation |
| `color` | All types | Color of the annotation line, fill, or marker |
| `label_color` | All types | Color of the label. Default: the annotation's `color` |
| `label_font_size` | All types | Label size in px. Default: 10 |
| `label_position` | threshold, event | `left`/`right` for thresholds (default `right`), `top`/`bottom` for events (default `top`) |
| `line_width` | threshold, event | Line thickness in px. Default: 1.5 |
| `line_style` | threshold, event | `solid`, `dashed` or `dotted`. Default: `dashed` for thresholds, `dotted` for events |
| `y_axis` | threshold, band | Set to `secondary` to position the annotation against the secondary Y axis |

> The editor's annotation rows expose **Type**, **Source/Value** (for entity-driven events and spans: **Entity**, **Attribute** and **State**), **Fill Under** for time spans *(v2026.12.3)*, **Label**, **Color**, **Opacity** and **Show Values**. The remaining options — `label_opacity`, `label_color`, `label_font_size`, `label_position`, `line_width`, `line_style` and `y_axis` — are YAML only.

Threshold and band values accept: `22.5` (number), `sensor.x` (entity state), `sensor.x.attribute` (entity attribute with nested path support).

**Live updates**: when a threshold or band value references a sensor or input helper, the annotation updates instantly as soon as that entity's state changes — no need to wait for the next data refresh. Combine with a HA template sensor to get seasonal or month-based thresholds that automatically move over time:

```yaml
# configuration.yaml
template:
  - sensor:
      - name: Solar Target
        state: >
          {% set m = now().month %}
          {% if m in [6,7,8] %}8000
          {% elif m in [4,5,9,10] %}5000
          {% else %}2000
          {% endif %}
        unit_of_measurement: kWh
```

```yaml
# card
annotations:
  - type: threshold
    value: sensor.solar_target
    label: Seasonal target
    color: "#1D9E75"
```

Use `show_values: false` on any threshold or band to hide the value label while keeping the line/band visible. When enabled (default), the numeric value appears alongside the label — or by itself if no label is set:

```yaml
annotations:
  - type: band
    value: 20
    value_end: 25
    label: "Comfort"
    color: "#1D9E75"
    show_values: false    # band visible, no text labels
```

**Manual timestamps** — event markers and time spans can use fixed timestamps instead of tracking an entity. Switch between Entity and Manual source in the editor, or set directly in YAML:

```yaml
annotations:
  - type: span
    start: "2026-04-15T08:00:00"
    end: "2026-04-15T18:00:00"
    label: "Day shift"
    color: "#ff9800"
  - type: event
    time: "2026-04-15T12:00:00"
    label: "Noon"
    color: "#e74c3c"
```

**Attribute matching** *(v4.03)* — entity-driven spans and events normally follow the entity's **state**. Add `attribute` to follow one of its attributes instead; `state` then holds the attribute value to match. A fan that is always `on` at a low speed, for example, can highlight only the periods it ran at full speed:

```yaml
annotations:
  - type: span
    entity: fan.wetroom_extractor_fan
    attribute: percentage     # follow this attribute instead of the state
    state: 100                # …and match this value
    label: "Boost"
    color: "#ff6a00"
  - type: event
    entity: climate.living_room
    attribute: hvac_action
    state: heating            # a marker each time heating starts
```

Numbers compare numerically (`100` matches `100.0`), everything else compares as text. Nested attributes are reached with dots (`forecast.0.condition`). The card asks Home Assistant for the full attribute history of that entity, including updates that changed only the attribute, so a speed change while the fan stays `on` is seen. In the editor, switch the row to the Entity source and fill **Entity**, **Attribute** and **State**.

<a id="area-under-a-line"></a>

**Area under a line** *(v2026.12.3)* — a time span colors the full height of the chart. Add `under` with an entity of the card, and it colors only the area under the line of that entity. Home Assistant's own history shows a thermostat this way: orange under the temperature while it is heating. `state` takes one value, so heating and cooling are two annotations under the same line:

```yaml
type: custom:statistics-graph-chart-card
card_header: Living Room
hours_to_show: 24
points_per_hour: 12            # one value every 5 minutes
lower_bound: 15                # a few degrees below your lowest temperature
entities:
  - entity: sensor.living_room_temperature
    name: Temperature
    graph_type: step
    show_fill: false           # only the heating and cooling times are filled
    color: "#90a4ae"
annotations:
  - type: span
    entity: climate.living_room
    attribute: hvac_action     # what the thermostat is doing
    state: heating
    under: sensor.living_room_temperature
    color: "#ff9800"           # orange while heating
  - type: span
    entity: climate.living_room
    attribute: hvac_action
    state: cooling
    under: sensor.living_room_temperature
    color: "#2196f3"           # blue while cooling
```

It works with bars too. Here the electricity price turns green while the car is charging:

```yaml
type: custom:statistics-graph-chart-card
card_header: Electricity Price
graph_start: day
show_full_period: true
group_by: hour
lower_bound: "~0"              # bars from zero, so that cheap hours stay visible
entities:
  - entity: sensor.electricity_price
    name: Price
    graph_type: bar
    decimals: 3
    color: "#90a4ae"
annotations:
  - type: span
    entity: binary_sensor.car_charging
    state: "on"
    under: sensor.electricity_price
    color: "#2ecc71"           # green while the car is charging
```

- **What `under` takes:** the ID of an entity on this card, its `statistic_id`, or the name shown on the card. If the card shows several attributes of one entity, add the attribute: `climate.living_room.current_temperature`. `true` means the first entity drawn. If an entity is on the card more than once, its first drawn line or bars count.
- **Lines, areas and steps:** the color fills the area from the line down to the bottom of the chart, or to the zero line if the chart shows it, also with [`show_fill: false`](Entity-Settings#option-show_fill). `fill_from: bottom` always fills down to the bottom: see [Where the color starts](#where-the-color-starts). For values below zero, such as a freezer's, it fills the area above the line, up to the zero line or to the top of the chart. In a stack only the layer of that entity is colored.
- **Bars:** every bar stands for its own period, so on an hourly chart a span that starts at 01:30 colors the right half of the 01:00 bar. The colored part shows when, not how much. In a stack only the segment of that entity is colored.
- **Height of the area:** the axis does not start at zero by itself. A [`lower_bound`](General-Settings#option-lower_bound) a few degrees below the lowest temperature gives the area its height; for values below zero it is an [`upper_bound`](General-Settings#option-upper_bound) a few degrees above the highest one.
- **The look of Home Assistant's history** comes from `graph_type: step`, `show_fill: false` and `points_per_hour: 12`, as in the first example. `group_by: raw` instead of `points_per_hour` draws every change at its exact time.
- **Color and label:** `opacity` is 0.5 unless you set it. `color`, `label` and a manual `start` / `end` work as for every span, and the label stays at the top of the chart. The label fades only when `opacity` is below 0.15, as on every span; `label_opacity` sets its strength directly.
- **Several lines:** list the colored entity first, or give it a lower [`z_index`](Entity-Settings#option-z_index), so that its color does not cover the other lines.
- **Hidden entities:** while the entity is not drawn (hidden in the legend, `show_graph: false`, `enabled: false`, on another [chart page](Layout-and-Appearance#-chart-pages), or without data), its spans are not drawn either. If `under` names something that is not on the card, or an entity drawn as a state strip or as candlesticks, the span keeps the full height.
- **More ideas:** the battery level while it is charging, the humidity while the fan runs, CO₂ while a window is open, the price in the cheap hours, or your holiday with a fixed `start` and `end`.

> **Editor:** Chart Settings → **Overlay** tab → *Annotations* → an annotation of the type *Time span* → **Fill Under**: *Full height* or an entity of the card, and beside it **Fill From** *(v2026.12.4)*: *Bottom of the chart* or *Zero line*. If the same entity is on the card twice, give the second row a name to see it in the list; rows with an attribute are listed anyway.

<a id="where-the-color-starts"></a>

**Where the color starts** *(v2026.12.4)* — if the axis goes below zero, the color under a line starts at the zero line. An outdoor temperature in winter is then colored below the line on mild hours and above the line in the frost. With `fill_from: bottom` the color always starts at the lower edge of the chart:

```yaml
type: custom:statistics-graph-chart-card
card_header: Outdoor Temperature
hours_to_show: 48
entities:
  - entity: sensor.outdoor_temperature
    name: Outside
    show_fill: false
annotations:
  - type: span
    entity: binary_sensor.heat_pump
    state: "on"
    under: sensor.outdoor_temperature
    fill_from: bottom          # always from the lower edge, also below zero
    color: "#ff9800"
```

| | `fill_from: bottom` | `fill_from: zero` |
|---|---|---|
| Full height (no `under`) | from the lower edge to the top *(default)* | from the zero line to the top. The part below zero stays free, for example for the bars of another entity |
| `under` a line | from the lower edge up to the line | between the zero line and the line *(default)* |
| `under` bars | the bar and the space below it, down to the lower edge | the bar *(default)* |

- If the chart does not show zero, `zero` changes nothing: the full height stays the full height.
- With `bottom`, an entity in a stack is colored down through the layers below it.
- The full height takes the zero line of the left axis; `y_axis: secondary` takes the one of the right axis.

**Opacity** — control the prominence of each annotation with the `opacity` option (0–1). Applies to all types: fill opacity for bands and spans, stroke opacity for threshold lines and event markers, **and the annotation's label** *(v3.32)* — so a faded annotation fades as a whole instead of keeping a solid caption on top.

Labels follow `opacity` **relative to that type's own default**, because the defaults differ for a good reason: a band fills a whole region, so it defaults to a light 0.15, while a line and a caption default to fully opaque. In practice:

| You write | Threshold / event label | Band / span label |
|---|---|---|
| nothing | fully opaque | fully opaque |
| `opacity: 0.15` | 15% | fully opaque *(0.15 is the band default — same rect, same label)* |
| `opacity: 0.5` | 50% | fully opaque |
| `opacity: 0.075` | 7.5% | 50% *(half the default → half strength)* |

So dimming an annotation **below its normal look** dims its label by the same proportion, and for thresholds and event markers — whose normal look is fully opaque — the label simply uses the value you set.

`label_opacity` overrides all of that when a label needs its own alpha:

```yaml
annotations:
  - type: band
    value: 18
    value_end: 24
    label: "Comfort zone"
    opacity: 0.04          # barely-there fill
    label_opacity: 0.9     # but a clearly readable caption
```

Annotations that never set `opacity` are unchanged: their labels stay fully opaque. One consequence worth knowing: `opacity: 0` on **any** annotation used to hide the shape while keeping its caption — that now hides the caption too, so add `label_opacity: 1` if you relied on it.

```yaml
annotations:
  - type: band
    value: 18
    value_end: 24
    color: "#1D9E75"
    opacity: 0.3        # more prominent than default 0.15
  - type: threshold
    value: 30
    color: "#e74c3c"
    opacity: 0.5         # semi-transparent line
```

**Jinja2 templates** — annotation fields `start`, `end`, `time`, `value`, `value_end`, and `label` accept Jinja2 templates. Values update automatically when referenced entities change:

```yaml
annotations:
  - type: threshold
    value: "{{ states('sensor.target_temperature') | float }}"
    label: "{{ states('input_text.target_label') }}"
    color: "#e74c3c"
  - type: span
    start: "{{ states('input_datetime.shift_start') }}"
    end: "{{ states('input_datetime.shift_end') }}"
    label: "Shift"
    color: "#ff9800"
```

</details>

<details>
<summary><strong>🙈 Auto Hide Entities</strong></summary>
<a id="-auto-hide-entities"></a>

Start the card with every series hidden — ideal for "pick what you want to see" dashboards with many entities.

```yaml
auto_hide_entities: true
show_legend: true
```


Click legend items to reveal series. Reveals stick for the session, and entities added later also start hidden.

### Only the quiet ones: `auto_hide_threshold` *(v2026.12.1)*

Add a threshold, and the card hides an entity only while **all** its values in the period shown match it. The others are drawn as usual:

```yaml
auto_hide_entities: true
auto_hide_threshold: "<10"
show_legend: true
entities:
  - entity: sensor.washer_power
  - entity: sensor.dryer_power
  - entity: sensor.router_power
    auto_hide_threshold: "<2"    # this entity has its own
```

| Expression | Hides an entity whose values are all |
|---|---|
| `"<10"` | below 10 |
| `">10"` | above 10 |
| `"=0"` | exactly 0 |
| `"<>0"` | anything but 0 |
| `"-5< >5"` | from -5 to 5 |
| `"<5 >10"` | below 5 or above 10 |

`<=` and `>=` work too. Put the expression in quotes.

- **It follows what you look at.** The card checks again when the date, the zoom or the values change. Zoomed in, only the zoomed part counts. An entity without any value there is hidden too.
- **A click wins.** An entity you show or hide in the legend stays that way until you click it again or reload the page.
- **An entity's own threshold replaces the card's.** To hide single entities without `auto_hide_entities`, set `auto_hide: true` and `auto_hide_threshold` on the entity; on a [comparison](Time-History-and-Comparison#-period-comparison) set `hide_on_load: true` and `auto_hide_threshold`.
- **Charts with one number per entity** (pie, ranking, gauge and so on) compare that number. An entity with `invert: true` is compared without its sign. State strips and the state timeline have no threshold.

### Out of the legend too: `auto_hide_from_legend` *(v2026.12.2)*

A hidden entity stays in the legend, dimmed, so that a click can show it. When most entities are quiet, that makes a long legend. With `auto_hide_from_legend: true` an entity leaves the legend while it is hidden and all its values in the period shown match its threshold, in the compact legend and in the legend with numbers:

```yaml
auto_hide_entities: true
auto_hide_threshold: "<10"
auto_hide_from_legend: true
show_legend: true
```

- **It comes back by itself** as soon as one of its values no longer matches: after another date, a zoom or a new value.
- **A click still works.** An entity you hide with a click stays in the legend while it has values to show, so another click brings it back.
- **Entities without a threshold stay**, also those that start hidden.
- A quiet entity can then be shown only from its state row.

### Editor

Chart Settings → Chart → Visual Options → **Auto Hide Entities**. Once it is on, **Threshold** *(v2026.12.1)* opens beside it and **Remove from Legend** *(v2026.12.2)* below it; that switch also appears when an entity or a comparison has Hide on Load. A single entity has the same two in its Graph tab: **Hide on Load** and **Threshold**. An expression the card does not understand gets a red frame and hides nothing.

</details>
