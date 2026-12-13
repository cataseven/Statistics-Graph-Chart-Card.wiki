# Examples

## Jump to

- [Basic: Single Sensor](#basic-single-sensor)
- [🌡️ Multi-Entity with Dual Axes](#-multi-entity-with-dual-axes)
- [⚡ Bar Chart with Legend](#-bar-chart-with-legend)
- [➕ Two Inverters Summed per Month (v4.03)](#-two-inverters-summed-per-month-v403)
- [➗ Heat Pump COP per Day (v4.07)](#-heat-pump-cop-per-day-v407)
- [🎯 Period Highlight](#-period-highlight)
- [📍 Crosshair Pins on an Energy Meter (v4.03)](#-crosshair-pins-on-an-energy-meter-v403)
- [🎨 Color Thresholds](#-color-thresholds)
- [📈 Rise/Fall Colors](#-risefall-colors)
- [🎨 Color Templates](#-color-templates)
- [➖ Average Line](#-average-line)
- [🔗 Attribute Reading](#-attribute-reading)
- [🔀 State Map — Non-Numeric Entities](#-state-map--non-numeric-entities)
- [📊 State Strip under a Temperature Curve (v4.03)](#-state-strip-under-a-temperature-curve-v403)
- [📌 Span Annotation from a Fan Attribute (v4.03)](#-span-annotation-from-a-fan-attribute-v403)
- [📏 Fixed Value Reference Line](#-fixed-value-reference-line)
- [〰️ Soft Bounds](#-soft-bounds)
- [🚧 Axis Limits](#-axis-limits)
- [📡 Dynamic Y Axis Bounds](#-dynamic-y-axis-bounds)
- [👆 Tap Actions](#-tap-actions)
- [🌅 Dynamic Graph Hours](#-dynamic-graph-hours)
- [⏩ Sparse Data with Points Per Hour](#-sparse-data-with-points-per-hour)
- [🎚️ Interval Picker & Attribute Switcher](#-interval-picker--attribute-switcher)
- [🔍 Scrollable Graph](#-scrollable-graph)
- [🎛️ Controller Card with Followers (v4.03)](#-controller-card-with-followers-v403)
- [📑 Several Charts in One Card (v4.08)](#-several-charts-in-one-card-v408)
- [↔️ Icon Position](#-icon-position)
- [🏆 Full Example](#-full-example)

## 💡 Examples


### Basic: Single Sensor

```yaml
type: custom:statistics-graph-chart-card
card_header: Bedroom
hours_to_show: 12
entities:
  - entity: sensor.bedroom_temperature
    name: Temperature
    color: "#ff6b35"
    icon: mdi:thermometer
```


---

<a id="-multi-entity-with-dual-axes"></a>

### 🌡️ Multi-Entity with Dual Axes

Combine temperature and humidity on the same card without the scales conflicting.


```yaml
type: custom:statistics-graph-chart-card
card_header: Climate
card_icon: mdi:home-thermometer
hours_to_show: 24
lower_bound_secondary: "~0"
upper_bound_secondary: "~100"
entities:
  - entity: sensor.temperature
    name: Temperature
    color: "#ff6b35"
    y_axis: primary
    icon: mdi:thermometer

  - entity: sensor.humidity
    name: Humidity
    color: "#00bcd4"
    y_axis: secondary
    icon: mdi:water-percent
```

---

### ⚡ Bar Chart with Legend

```yaml
type: custom:statistics-graph-chart-card
card_header: Energy Today
group_by: hour
entities:
  - entity: sensor.daily_energy
    name: Consumption
    graph_type: bar
    color: "#2ecc71"
    show_in_legend: true
    aggregate_func: change
```

`show_in_legend: true` prints the stats row; choose which numbers with `legend_stats` — any combination of `min`, `avg`, `max`, `last`, `sum` and, new in v3.32, `live` (the entity's state right now, whatever period the chart shows); add `unit` *(v4.09)* to print the unit after each value.


---

### ➕ Two Inverters Summed per Month *(v4.03)*

Add two production meters into one series without a template sensor. With `ref_op: add` and a delta aggregation (`sum`, `change`, `diff` or `delta`) both entities are aggregated the same way first and then combined bucket by bucket — so each month is the sum of both inverters' daily production.


```yaml
type: custom:statistics-graph-chart-card
card_header: PV Production
graph_start: year
group_by: month
entities:
  - entity: sensor.goodwe_today_s_pv_generation
    name: Total production
    ref_entity: sensor.solaredge_production_today
    ref_op: add
    aggregate_func: sum
    graph_type: bar
    color: "#f1c40f"
    show_in_legend: true
```

- A bucket in which one side has no data counts that side as 0, so a month with only one inverter reporting still shows the other's production.
- `price_entity`, if set, is applied to both sides.
- The bucket-wise path needs an `entity:` series in a bucketed chart — a `statistic_id`-only or attribute series still renders empty.
- `subtract` and `reverse_subtract` work the same way (production minus consumption per day, for example); the result keeps the main entity's unit.
- With level aggregations (`avg`, `min`, `max`, `last`, `first`, `median`) the reference is combined sample by sample instead — see [Two-Entity Math](Data-Sources-and-Math#-two-entity-math-ref_entity).

---

### ➗ Heat Pump COP per Day *(v4.07)*

Divide two energy meters per day — heat delivered ÷ electricity used — for a daily coefficient of performance. When the reference is a meter (`state_class: total` or `total_increasing`) and the aggregation is `change`, `diff`, `sum` or `delta`, both meters are totalled per bucket first and then the totals are divided.

```yaml
type: custom:statistics-graph-chart-card
card_header: Heat pump
show_date_picker: true
date_picker_modes: [week, month]
group_by: date
entities:
  - entity: sensor.heat_pump_energy_output_heating
    name: COP
    ref_entity: sensor.heat_pump_electricity_used_heating
    ref_op: divide
    aggregate_func: change
    graph_type: bar
    unit: COP
```

- Each bar is that day's heat ÷ that day's electricity; the state row shows the newest bar — today's COP so far.
- A day whose electricity is 0 or missing stays empty instead of showing an infinite ratio; a day with electricity but no heat shows 0.
- `reverse_divide` gives electricity ÷ heat with the same rule. `price_entity` multiplies the main entity only, so for the cost of one kWh of heat make the electricity meter the `entity:`, add the tariff as `price_entity` and keep `ref_op: divide` with the heat meter as `ref_entity`.
- Dividing by a level instead (an `input_number`, a floor area, a `measurement` sensor) keeps the sample-by-sample rule.

---

### 🎯 Period Highlight

On bar charts, hovering a bar shades the background of the entire period under the cursor — a soft band spanning the full bar slot — so it is immediately clear which period a tooltip or value belongs to. It is most useful with several entities drawn side by side, where the thin gaps between adjacent periods otherwise make the boundaries hard to read.


```yaml
type: custom:statistics-graph-chart-card
hours_to_show: 168
period_highlight: true
period_highlight_color: rgba(128,128,128,0.3)   # optional; empty = subtle theme grey
group_by: date
entities:
  - entity: sensor.garage_temp
    graph_type: bar
  - entity: sensor.kids_room_temp
    graph_type: bar
  - entity: sensor.living_room_temp
    graph_type: bar
```

- Off by default. Enable with `period_highlight: true`.
- `period_highlight_color` accepts any CSS color (hex, rgba, name) or variable. You can also set the `--sgc-period-highlight-color` CSS variable from a theme or `card_mod`. Leave it empty for a subtle theme grey.
- The band follows the hovered period, so it lines up exactly with the bar group beneath it. On an hourly chart it runs from one hour label to the next, like the [bars](Layout-and-Appearance#-period-bars) *(v2027.01.1)*.
- Works whether or not `show_tooltip` is enabled — turn the tooltip off and you still get the period band on hover.
- In the visual editor it lives in the **Tooltip** section.
- Available in Timeline mode, on charts with bars.

---

### 📍 Crosshair Pins on an Energy Meter *(v4.03)*

On a phone the hover tooltip is gone the moment your finger lifts. With `crosshair: true` a tap **pins** the crosshair and the tooltip stays; with `crosshair_pins: 2` a second tap places pin **B** and the tooltip reads the change between the two points — for a cumulative meter that is the consumption between them, no mental arithmetic needed.


```yaml
type: custom:statistics-graph-chart-card
card_header: Energy Meter
hours_to_show: 24
crosshair: true
crosshair_pins: 2          # 1 (default) or 2
crosshair_delta: true      # default: Δ rows when two pins are placed
crosshair_legend: true     # optional: pinned values next to the legend entries
entities:
  - entity: sensor.energy_meter_total
    name: Meter
    color: "#2ecc71"
    show_in_legend: true
```

- Tap (or click) once for pin **A**, again for pin **B**; drag a pin line to move it. Once all pins are placed, a tap on empty graph area clears them.
- The tooltip header becomes *A → B* with the time span between the pins, every series shows *value A → value B*, and the **Δ** row gives the change as a value and a percentage (green up, red down). With more than one numeric series a *Total A → B* row is added.
- `crosshair_legend: true` repeats the pinned values next to each legend entry.
- While `crosshair` is on, a tap places a pin instead of drilling down — combine `drill_down` with `crosshair: false`.
- Pins are session state: not saved, not part of PNG exports. The pinned time travels through [Tooltip Sync](Multi-Card-Sync#-tooltip-sync), so synced cards show their tooltip at that moment too.
- Editor location, one-pin behavior and the touch gestures: [Crosshair Pins](Zoom-Export-and-Tools#-crosshair-pins).

---

### 🎨 Color Thresholds

Colorize the graph based on value ranges. Two independent settings control the behavior:

- **Direction** — which axis the colors are painted along:
  - `vertical` *(default)* — Y-axis gradient. The entire chart is colored based on value height.
  - `horizontal` — per-segment coloring along the time axis. Each line segment gets the color matching its data value.

- **Transition** — how colors change at threshold boundaries:
  - `smooth` *(default)* — gradual interpolation between adjacent threshold colors.
  - `hard` — instant color switch exactly at the threshold value.


```yaml
type: custom:statistics-graph-chart-card
entities:
  - entity: sensor.outdoor_temperature
    name: Outdoor Temp
    color: threshold
    state_color: threshold
    color_thresholds:
      enabled: true
      direction: vertical   # or: horizontal
      transition: smooth     # or: hard
      values:
        - value: 0
          color: "#3498db"
        - value: 15
          color: "#2ecc71"
        - value: 25
          color: "#f39c12"
        - value: 35
          color: "#e74c3c"
```

All four direction × transition combinations are available from the editor under Colors → Color Thresholds.

Setting `color: threshold` propagates threshold colors to the state row dot as well. Setting `state_color: threshold` colors the displayed value text.

**The fill follows the thresholds too.** With the default vertical direction the area under the line takes the threshold colors by height, just like the line. How strong it is depends on `fill_opacity` and `gradient`:

- no `fill_opacity`: one even strength (0.3) — every band equally visible;
- `fill_opacity` set, `gradient: true` (the default): `fill_opacity` at the top of the fill, fading to an eighth of it towards zero. On a chart that crosses zero with two threshold bands (e.g. purple above zero, green below) the purple fades down and the green fades up to almost transparent at the zero line. The fade dims the lowest band too — use `gradient: false` if every band must stay equally strong;
- `fill_opacity` set, `gradient: false`: an even fill at half of `fill_opacity` (`0.6` gives the classic look).

```yaml
entities:
  - entity: sensor.living_room_temperature
    fill_opacity: 0.6          # 0–1: the colored fill starts at 0.6 under the line
    gradient: true             # default; false = even fill at half of fill_opacity
    color_thresholds:
      enabled: true
      values:
        - { value: 15, color: "#5b9bd5" }
        - { value: 20, color: "#6fbf5a" }
        - { value: 28, color: "#f0a33c" }
```

With `direction: horizontal` or `source: raw` every segment's fill takes its own color and follows `fill_opacity` and `gradient` like a plain fill, each segment fading towards zero (towards the zero line from both sides when the values cross zero).

**Colors that follow the range on the chart** *(v2026.12.1)*. With `relative: true` the values are percentages: `0` is the lowest value on the chart, `100` the highest. That suits electricity prices: the cheapest hour is green and the most expensive one red, whatever the day costs.

```yaml
type: custom:statistics-graph-chart-card
graph_start: day
show_full_period: true
group_by: hour
entities:
  - entity: sensor.electricity_price
    graph_type: bar
    decimals: 3
    state_adaptive_color: true   # the current price in the same colors
    color_thresholds:
      enabled: true
      relative: true
      values:
        - value: 0
          color: "#4caf50"
        - value: 50
          color: "#ffeb3b"
        - value: 100
          color: "#f44336"
```

The colors adapt when you zoom, pick another day or new prices arrive. What `0` and `100` stand for on the other chart types: [Color Thresholds](Reference#-color-thresholds).

**Dynamic thresholds from entities.** Both the `value` and the `color` of each threshold entry can be an entity reference instead of a fixed literal. Use `sensor.x` for an entity's state or `sensor.x.attribute` for one of its attributes (nested attribute paths are supported). This lets thresholds track other sensors — a seasonal comfort target, a calculated limit, or a color served by a template sensor — and they update live as those entities change, without waiting for the next data refresh.

```yaml
color_thresholds:
  enabled: true
  values:
    - value: sensor.heating_setpoint        # threshold follows a sensor's state
      color: "#3498db"
    - value: sensor.comfort.upper           # or one of its attributes
      color: sensor.theme_colors.warn       # the color can be entity-driven too
```

---

### 📈 Rise/Fall Colors

Color each graph segment green when rising and red when falling — without needing to define any value thresholds. `trend_period_hours` controls how sensitive the detection is.


```yaml
type: custom:statistics-graph-chart-card
entities:
  - entity: sensor.stock_price
    name: Price
    rise_fall_colors:
      enabled: true
      increase: "#2ecc71"
      decrease: "#e74c3c"
      stable: "#95a5a6"
    trend_period_hours: 2
```

---

### 🎨 Color Templates

Use Jinja2 templates in any color field to manage colors centrally. Create a single template sensor with all your entity colors, and every card updates when you change it.


**Setup: Create a central color sensor**

```yaml
# configuration.yaml → template section
template:
  - sensor:
      - name: "Entity Colors"
        unique_id: entity_colors_map
        state: "ok"
        attributes:
          entities: >-
            {{
              {
                "Temperature": "#FF6B6B",
                "Humidity": "#2ecc71",
                "Solar": "#f1c40f"
              }
            }}
```

**Usage in card YAML:**

```yaml
entities:
  - entity: sensor.temperature
    color: "{{ state_attr('sensor.entity_colors','entities')['Temperature'] | default('#ff4757') }}"
    icon_color: "{{ states('input_select.theme_accent') }}"
```

Templates are evaluated server-side by HA via WebSocket subscriptions — colors update automatically when dependencies change, with no polling. In the editor, typing `{{` in any color field dims the picker automatically.

Works with `color`, `point_colors`, `icon_color`, `state_color`, and all card-level color options (`y_axis_color`, `x_axis_color`, `y_grid_color`, `x_grid_color`, `card_icon_color`).

---

### ➖ Average Line

Draw a dashed reference line at the mean value over the visible time window. Useful for spotting trends at a glance.


```yaml
type: custom:statistics-graph-chart-card
hours_to_show: 24
entities:
  - entity: sensor.outdoor_temperature
    name: Temperature
    color: "#ff6b35"
    show_average: true

  # Multiple entities each show their own average in their own color
  - entity: sensor.indoor_temperature
    name: Indoor
    color: "#00bcd4"
    show_average: true
```

---

### 🔗 Attribute Reading

Read a specific attribute instead of the main entity state. Supports dot notation for nested paths.

```yaml
type: custom:statistics-graph-chart-card
entities:
  # Simple attribute
  - entity: weather.home
    name: Humidity
    attribute: humidity
    icon: mdi:water-percent

  # Nested attribute (e.g. first forecast entry)
  - entity: weather.home
    name: Forecast Temp
    attribute: forecast.0.temperature
    icon: mdi:thermometer
```

> Since **v3.32** you no longer have to hand-write a `name:` just to tell two attributes of the same entity apart. Set `include_attribute_name: true` at card level for `Home · Humidity`, or `use_only_attribute_name: true` for just `Humidity` — applied to the state row, legend, tooltip, stats and exports. Rows that plot the entity state itself, and rows with an explicit `name:`, are left alone.


---

### 🔀 State Map — Non-Numeric Entities

Use `state_map` to graph entities with string states like `input_boolean`, `binary_sensor`, or `input_select`. States are mapped to numbers in the order they are listed, starting at 0.

**The Y-axis automatically shows the original state names instead of numeric indexes** — so a washing machine graph displays `idle`, `running`, `done` on the axis, not `0`, `1`, `2`. The chart tooltip shows the matching entry's label too (nearest entry when values are aggregated) — *improved in v3.29: timeline tooltips previously showed the numeric index.*


You can optionally provide friendly display labels with the `label` field — useful when the raw state is technical (`armed_home`) but you want a cleaner axis (`Home`):

```yaml
type: custom:statistics-graph-chart-card
entities:
  # binary_sensor → 0 (off) / 1 (on), axis shows "off" / "on"
  - entity: binary_sensor.front_door
    name: Front Door
    color: "#9b59b6"
    graph_type: step
    state_map:
      - value: "off"
      - value: "on"

  # With friendly labels — axis shows "Idle" / "Running" / "Done"
  - entity: sensor.washing_machine
    name: Washing Machine
    graph_type: step
    state_map:
      - value: "idle"
        label: Idle
      - value: "running"
        label: Running
      - value: "done"
        label: Done

  # input_select → 0 / 1 / 2 / 3
  - entity: input_select.heating_mode
    name: Heating Mode
    state_map:
      - value: "off"
      - value: "eco"
      - value: "comfort"
      - value: "boost"
```

In the visual editor, the State Map textarea accepts a `value, label, color` syntax — one line per state, with the label and color both optional. Any CSS color works (name, hex, or `var(--…)`):

```
off, Idle, grey
on, Running, green
```

These colors are used as the **segment color in `state_timeline`** mode (and for the dot/marker elsewhere). Colors set in YAML — `color:` under a `state_map` entry — are preserved when you re-open the card in the editor.

> Auto-detected for `binary_sensor`, `input_boolean`, and any `input_select` entity in step mode — you don't need to define a `state_map` for those, the card detects available states automatically and labels the axis accordingly.

#### Compass axis for wind direction *(v3.29)*

`state_map` also works as a **pure axis-label list for numeric sensors**: entries that never match the state are ignored for data (the numeric value passes through), but the axis and tooltip still use them as labels. Combined with `value_transform`, this turns a wind-direction sensor (0–360°) into a compass chart — no custom formatter functions needed:

```yaml
type: custom:statistics-graph-chart-card
card_header: Daily Wind Direction
graph_start: day
group_by: interval
points_per_hour: 2          # 30-minute buckets
show_y_axis: true
y_axis_ticks: 8             # a label every 45° (N, NE, E, …); use 16 for all sectors
entities:
  - entity: sensor.wind_direction
    name: Wind Direction
    aggregate_func: avg
    decimals: 0
    unit: ""
    value_transform: "return 16 - (((x % 360) + 360) % 360) / 22.5;"
    state_map:              # axis labels, bottom → top (index 0..16)
      - value: ""
      - value: "NNW"
      - value: "NW"
      - value: "WNW"
      - value: "W"
      - value: "WSW"
      - value: "SW"
      - value: "SSW"
      - value: "S"
      - value: "SSE"
      - value: "SE"
      - value: "ESE"
      - value: "E"
      - value: "ENE"
      - value: "NE"
      - value: "NNE"
      - value: "N"
```

The transform maps 0° (N) to the top of the axis and the tooltip shows the compass name of the hovered value (`SSW`, not `202°`). The empty first entry keeps `N` from being printed twice (0° and 360° are the same direction).

Two honest limitations of the recipe:

- **The last sliver before due north** (≈349°–360°) rounds onto that unlabeled wrap entry, so the tooltip shows a small number there instead of `N`. If northerly winds dominate your site, give the first entry `value: "N"` instead — the tooltip then always reads `N`, at the cost of the axis printing `N` at the bottom rather than the top.
- **Averaging compass degrees is circular math done linearly**: a bucket whose samples straddle the 0°/360° seam (e.g. 350° and 10°) averages to ~180° and gets labeled `S`. This artifact is inherent to `avg` on wind degrees — the apexcharts setup this recipe replaces has exactly the same behavior.


---

### 📊 State Strip under a Temperature Curve *(v4.03)*

Set `graph_type: state_strip` on an entity to draw it as a band of colored states **under the X axis** instead of as a curve — on the same time scale as the lines above it. This is the way to see *why* a curve moved: when the air conditioner ran, when the window was open.


```yaml
type: custom:statistics-graph-chart-card
card_header: Living Room
hours_to_show: 24
state_strip_height: 16      # default; 6–60 px per strip row
state_strip_labels: true    # default; false = clean color bands, the tooltip still names the state
entities:
  - entity: sensor.room_temperature
    name: Temperature
    color: "#ff6b35"

  # colored automatically, one color per state
  - entity: binary_sensor.air_conditioner
    name: AC
    graph_type: state_strip

  # your own colors and labels via state_map
  - entity: binary_sensor.balcony_window
    name: Window
    graph_type: state_strip
    state_map:
      - value: "off"
        label: Closed
        color: grey
      - value: "on"
        label: Open
        color: "#3498db"
```

- Any number of strips — each one gets its own row under the axis, in configuration order.
- Binary and select-style entities are colored automatically. To choose your own, give the entity a `state_map` with a `color:` per state — the same option the [State Timeline](Chart-Modes#state-timeline) chart mode uses.
- Hovering the chart adds the strip's state to the tooltip next to the numeric values (*AC on*); pointing at the strip itself also tells when that state began and ended and how long it lasted *(v2026.12.2)*. The strip's current state also appears in the state row. Strips never take part in the Y axis, the totals, stacking or auto-scaling — they carry states, not numbers.
- Strips are drawn inside the card's existing height, so the curve area shrinks a little for each row. Raise `height` (or lower `state_strip_height`) to taste.
- A strip stops at *now*: the last known state is never drawn into the future, even with `show_full_period: true`.
- Strips always read raw recorder history and are never bucketed; on `group_by: month` / `year` views they are not drawn. Timeline mode only. Full guide: [State Strips](Chart-Modes#state-strips-new-in-v403).

---

### 📌 Span Annotation from a Fan Attribute *(v4.03)*

Entity-driven `span` and `event` annotations normally follow the entity's **state**. Add `attribute` to follow one of its attributes instead — `state` then holds the attribute value to match. A fan that is always `on` at a low speed can highlight only the periods it ran at full speed:


```yaml
type: custom:statistics-graph-chart-card
card_header: Wet Room
hours_to_show: 24
entities:
  - entity: sensor.wetroom_humidity
    name: Humidity
    color: "#00bcd4"
annotations:
  - type: span
    entity: fan.wetroom_extractor_fan
    attribute: percentage     # follow this attribute instead of the state
    state: 100                # …and match this value
    label: "Boost"
    color: "#ff6a00"
```

- Numbers compare numerically (`100` also matches `100.0`), everything else compares as text. Nested attributes are reached with dots (`forecast.0.condition`).
- The same works for an `event` marker — `attribute: hvac_action` with `state: heating` on a `climate.` entity puts a marker at every heating start.
- The card asks Home Assistant for the full attribute history of that entity, including updates that changed only the attribute, so a speed change while the fan stays `on` is seen.
- An entity-driven span ends at *now* — it is never drawn into the future, even with `show_full_period: true`.
- The span colors the full height of the chart. Add `under: sensor.wetroom_humidity` to it *(v2027.01.1)*, and it colors only the area under the humidity line: see [Area under a line](Zoom-Export-and-Tools#area-under-a-line).
- In the editor, entity-driven annotation rows have **Entity**, **Attribute** and **State** fields. All annotation types and options: [Annotations](Zoom-Export-and-Tools#-annotations).

---

### 📏 Fixed Value Reference Line

Draw a flat horizontal line at the current value of an entity. Useful for showing targets or limits alongside historical data.

```yaml
type: custom:statistics-graph-chart-card
entities:
  - entity: sensor.room_temperature
    name: Temperature
    color: "#ff6b35"

  - entity: input_number.target_temperature
    name: Target
    color: "#2ecc71"
    fixed_value: true
    show_fill: false
    line_width: 1.5
```

The target is also listed in the tooltip and counted in its Total; [`hide_on_tooltip: true`](Entity-Settings#option-hide_on_tooltip) *(v2026.12.1)* leaves it out.


---

<a id="-soft-bounds"></a>

### 〰️ Soft Bounds

Use a `~` prefix to create a soft bound — the axis will prefer the value but expand if data exceeds it. Hard bounds (no prefix) force the axis edge regardless of data.

```yaml
type: custom:statistics-graph-chart-card
entities:
  - entity: sensor.battery_level
    name: Battery
    lower_bound: "~0"    # prefer 0 as minimum; expands if data goes below
    upper_bound: "~100"  # prefer 100 as max; expands if data exceeds
```


---

### 🚧 Axis Limits

Use a `!` prefix to create a limit *(v2026.12.1)* — the axis zooms in on the data but never goes past the limit. A rainy day with a humidity between 92 and 96 % fills the chart, and a day at 100 % still ends at 100.

```yaml
type: custom:statistics-graph-chart-card
lower_bound: "!0"      # the quotes are required
upper_bound: "!100"
min_bound_range: 5     # optional: the axis always covers at least 5 %
entities:
  - entity: sensor.outdoor_humidity
    name: Humidity
```


---

### 📡 Dynamic Y Axis Bounds

Bind the Y axis min/max to another entity for a fully dynamic range — a sensor, or a helper you can turn from the dashboard.

```yaml
type: custom:statistics-graph-chart-card
entities:
  - entity: sensor.power_output
    name: Power
    lower_bound: 0
    upper_bound: sensor.max_capacity
```

Since **v4.04** the same works card-level, with the soft `~` prefix, and on `min_bound_range`. Use an `input_number` for a slider that stretches the axis, an `input_select` for named presets:

```yaml
type: custom:statistics-graph-chart-card
lower_bound: "~input_number.chart_floor"   # soft: data below still expands the axis
upper_bound: input_select.chart_ceiling    # Auto / 50 / 100 / 200
min_bound_range: input_number.chart_min_span
entities:
  - entity: sensor.power_output
```

Move the slider or pick a preset and the chart rescales at once — on this card and on every other card pointing at the same helper, with no trip back to the database. Pick the `input_select`'s `Auto` option (any value that isn't a number) and that edge goes back to auto-scale. All six bound fields in the editor are free text, so entity IDs can be typed straight in — a plain number is still saved as a number. See [Bounds](Reference#-bounds).


---

### 👆 Tap Actions

Trigger actions when tapping an entity's state row.


```yaml
type: custom:statistics-graph-chart-card
entities:
  # Open entity detail dialog
  - entity: sensor.temperature
    tap_action:
      action: more-info

  # Navigate to another dashboard
  - entity: sensor.energy
    tap_action:
      action: navigate
      navigation_path: /lovelace/energy

  # Call a service
  - entity: binary_sensor.pump
    tap_action:
      action: call-service
      service: switch.toggle
      service_data:
        entity_id: switch.pump

  # Fire DOM event (browser_mod popup, YAML only)
  - entity: sensor.power
    tap_action:
      action: fire-dom-event
      browser_mod:
        service: browser_mod.popup
        data:
          content:
            type: custom:mini-graph-card
            entity: sensor.power
```

---

### 🌅 Dynamic Graph Hours

Filter data to specific hours each day using sensor values. Ideal for solar panels (sunrise to sunset) or business hours.


```yaml
type: custom:statistics-graph-chart-card
graph_start_hour: sensor.sunrise_hour
graph_end_hour: sensor.sunset_hour
hours_to_show: 168
show_date_picker: true
entities:
  - entity: sensor.solar_power
```

Create template sensors that output fractional hours:

```yaml
template:
  - sensor:
      - name: "Sunrise Hour"
        unique_id: sunrise_hour
        state: >
          {% set dt = state_attr('sun.sun', 'next_rising') | as_datetime | as_local %}
          {{ dt.hour + dt.minute / 60 }}
      - name: "Sunset Hour"
        unique_id: sunset_hour
        state: >
          {% set dt = state_attr('sun.sun', 'next_setting') | as_datetime | as_local %}
          {{ dt.hour + dt.minute / 60 }}
```

When viewing multiple days, data outside the specified hours is hidden and lines break naturally between days. Both `graph_start_hour` and `graph_end_hour` accept fixed numbers (`6`, `22`, `6.5` for 06:30) or entity IDs.

---

### ⏩ Sparse Data with Points Per Hour

For sensors that update infrequently (e.g. weather), use a higher `points_per_hour` with forward-fill. Empty buckets inherit the last known value, producing a clean step-line instead of scattered dots.


```yaml
type: custom:statistics-graph-chart-card
points_per_hour: 12
hours_to_show: 24
entities:
  - entity: weather.home
    attribute: humidity
    name: Humidity
    smooth: false  # step-like appearance is more accurate for infrequent updates
```

---

<a id="-interval-picker--attribute-switcher"></a>

### 🎚️ Interval Picker & Attribute Switcher

Add on-card controls for quick time range switching and live attribute exploration — no need to open the editor.


```yaml
type: custom:statistics-graph-chart-card
card_header: Weather Station
hours_to_show: 24
show_interval_picker: true
interval_picker_position: left
show_attribute_list: true
attribute_list_position: right
entities:
  - entity: weather.home
    name: Temperature
    attribute: temperature
    color: "#ff6b35"

  - entity: weather.home
    name: Humidity
    attribute: humidity
    color: "#00bcd4"
```

The interval picker displays buttons for the default set: 1H, 2H, 4H, 8H, 12H, 24H, and 7D. Clicking a button temporarily overrides `hours_to_show`; clicking again deselects it and returns to the original range.

To customize which buttons appear, use `interval_options`:

```yaml
# Show only the intervals you need — fits on one row on mobile
show_interval_picker: true
interval_options:
  - "2H"
  - "12H"
  - "24H"
  - "7D"
  - "30D"
```

```yaml
# Minute buttons next to the hours — keep 1H as the home range
hours_to_show: 1
show_interval_picker: true
interval_options: ["15m", "30m", "1H", "24H"]
auto_scale_points: true      # one point per minute below one hour
```

Minute buttons work like the others: the card remembers the pick, `default_interval: "30m"` opens there, and an `interval_picker_group` carries them to every card of the group. Without `auto_scale_points` every button keeps your `points_per_hour` (2 by default = one point per 30 minutes), so a 15-minute view would show one or two points.

Available labels: `15m`, `30m`, `1H`, `2H`, `4H`, `8H`, `12H`, `24H`, `3D`, `7D`, `14D`, `30D`, `90D`, `6M`, `1Y` (`m` = minutes, `M` = months). The editor also provides a **Visible Intervals** checkbox grid under the Interval Picker toggle (Chart Settings → Overlay).

To always open on one of those buttons, set [`default_interval`](General-Settings#option-default_interval) *(new in v4.04)*:

```yaml
show_interval_picker: true
hours_to_show: 24
default_interval: "12H"
```

Without it the card remembers the last button you pressed on that card and restores it after a reload. With it, that button is selected on every load — you can still click your way to another range, and the next reload returns to `default_interval`. The editor has the same list as **Default Interval**, directly under the Visible Intervals grid, with *Auto* for the remembered behaviour.

If the range on screen is not one of the visible buttons — `hours_to_show: 36`, or a `default_interval` you left out of `interval_options` — the picker adds a button for it (`36H`), sorted into place, and shows it as the selected one, so the bar never opens with nothing highlighted *(v4.04)*.

The attribute list shows a dropdown per entity with a color-coded dot. Select any numeric attribute to instantly re-graph with that data — the graph, state row, and tooltip all update live. The dropdown uses Home Assistant's own translated attribute names, the same wording `include_attribute_name` / `use_only_attribute_name` put in the series label, so the picker and the label can't disagree — and if you switch those options on, the label follows whatever attribute you pick here.

Both controls share a single toolbar row and wrap automatically on narrow cards.

---

### 🔍 Scrollable Graph

Load a wide time range but show only a portion at a time — scroll to explore.


```yaml
type: custom:statistics-graph-chart-card
card_header: Weekly Overview
hours_to_show: 168        # 7 days of data
max_visible_interval: 24  # show 24h at a time
scroll_mode: wheel         # or: scrollbar
entities:
  - entity: sensor.temperature
    color: "#ff6b35"
```

The graph starts scrolled to the right (most recent data). Y-axis labels stay fixed while the graph content scrolls underneath. Scroll position is preserved across HA state updates.

| `scroll_mode` | Behavior |
|---------------|----------|
| `scrollbar` | Thin visible scrollbar *(default)* |
| `wheel` | Mouse wheel scrolls horizontally, no visible scrollbar |

On mobile/touch devices, swipe always works regardless of the scroll mode setting.

> 💡 Combines well with the **Interval Picker** — select "7D" to get a wide range, then scroll through it with a 6-hour visible window.

---

<a id="-controller-card-with-followers-v403"></a>

### 🎛️ Controller Card with Followers *(v4.03)*

One picker bar for a whole dashboard. A **Statistics Graph Chart Controller** is a one-row card that contains only the date-picker bar — no chart, no entities, no data of its own — and drives every chart card that shares its `sync_group`. The chart cards need nothing but the same group name.


```yaml
# Card 1 — the controller (card picker: "Statistics Graph Chart Controller")
type: custom:statistics-graph-chart-controller
sync_group: home
card_header: Period
date_picker_modes: [day, week, month, year, last_1h, last_6h, last_12h, last_24h, last_7d, last_30d]   # the default set
date_picker_default_mode: last_24h    # optional: open here on every load

# Card 2 — Temperature (follows the controller, no picker of its own)
type: custom:statistics-graph-chart-card
sync_group: home
card_header: Temperature
entities:
  - entity: sensor.living_room_temperature
    color: "#ff6b35"

# Card 3 — Power (also follows)
type: custom:statistics-graph-chart-card
sync_group: home
card_header: Power
entities:
  - entity: sensor.house_power
    color: "#3498db"
```

- Calendar periods (D/W/M/Y with ◀ ▶, the calendar popup with presets and custom ranges) and rolling windows (`1H`, `6H`, `12H`, `24H`, `7D`, `30D` …) share one bar with one active state. Choose the buttons with `date_picker_modes`.
- The ↺ **Reset** button returns to `date_picker_default_mode` (or the first visible mode) and clears a custom range. A controller shows it by default (`date_picker_reset: false` hides it); a normal chart card gets it with `date_picker_reset: true`.
- `sync_group` fills the picker group keys that are left empty (`date_picker_group`, `pph_picker_group`, `group_by_picker_group`, and `interval_picker_group` on chart cards), so one name is enough on both sides. Follower cards should not show a date picker of their own — if one does, both are masters and the last click wins.
- A chart card that loads after the controller asks for the current period when it connects, so it never starts out of step. The selection is remembered per group in the browser.
- The controller can also host the **Resolution** and **Group By** pickers (`show_pph_picker: true` / `show_group_by_picker: true`); Reset clears those overrides too.
- Any card becomes a controller with `chart_mode: controller`. The card reports one row (`rows: auto`, full width in Sections view by default); override with `grid_options`.
- More on picker groups: [Date Picker](Time-History-and-Comparison#-date-picker) and [Multi-Card Sync](Multi-Card-Sync).

---

### 📑 Several Charts in One Card *(v4.08)*

One card, two charts. Per-entity `graph_group` draws every group of entities on a **page** of its own — here the power bars on the main page and the three temperatures on a *Climate* page — and a strip under the graph — a dot per page with ‹ › beside them — switches between them. The pages share the card's data, height, pickers and zoom; the chart, the legend and the state rows change with the page.


```yaml
type: custom:statistics-graph-chart-card
card_header: Living Room
hours_to_show: 24
show_legend: true
entities:
  - entity: sensor.house_power              # no graph_group → the main page
    graph_type: bar
    color: "#3498db"
  - entity: sensor.living_room_temperature
    graph_group: Climate                    # these three share the "Climate" page
    color: "#ff6b35"
  - entity: sensor.bedroom_temperature
    graph_group: Climate
    color: "#2ecc71"
  - entity: sensor.kitchen_temperature
    graph_group: Climate
    color: "#f1c40f"
```

- Entities without a `graph_group` form the main page; every distinct name makes another page, in the order the names first appear. The card opens on the first page — here the main page, because the power sensor comes first.
- Click or tap ‹ › or a dot to turn the page — the strip shows no names, hover a dot to see its group; a mouse drag inside the plot zooms, as always. The compact legend and the state rows follow the page on screen: the power value on the main page, the three temperatures on the *Climate* page.
- Works in every chart mode and needs no second card or sync group. Option reference: [`graph_group`](Entity-Settings#option-graph_group); guide: [Chart pages](Layout-and-Appearance#-chart-pages).

---

<a id="-icon-position"></a>

### ↔️ Icon Position

Place the header icon on the right side for a different layout feel.


```yaml
type: custom:statistics-graph-chart-card
card_header: Living Room
card_icon: mdi:thermometer
card_icon_position: right   # default: left
entities:
  - entity: sensor.temperature
    color: "#ff6b35"
```

---

### 🏆 Full Example

A complete card showing most features together.


```yaml
type: custom:statistics-graph-chart-card
card_header: Home Climate
card_icon: mdi:home-thermometer
card_icon_color: "#ff6b35"
align_header: left
hours_to_show: 24
points_per_hour: 6
height: 180
show_grid: true
show_tooltip: true
animate_graph: false
update_interval: 60

entities:
  - entity: sensor.living_temperature
    name: Temperature
    color: "#ff6b35"
    icon: mdi:thermometer
    y_axis: primary
    show_in_legend: true
    show_extrema: click
    show_average: true
    decimals: 1
    gradient: true
    state_adaptive_color: true
    color_thresholds:
      enabled: true
      transition: smooth
      values:
        - value: 18
          color: "#3498db"
        - value: 22
          color: "#2ecc71"
        - value: 28
          color: "#e74c3c"

  - entity: sensor.living_humidity
    name: Humidity
    color: "#00bcd4"
    icon: mdi:water-percent
    y_axis: secondary
    show_in_legend: true
    decimals: 0
    lower_bound: "~0"
    upper_bound: "~100"
```

---
