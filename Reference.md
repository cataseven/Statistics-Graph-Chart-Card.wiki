# Reference

## Jump to

- [🧮 Aggregation Functions](#-aggregation-functions)
- [🕐 Date Formats](#-date-formats)
- [〰️ Bounds](#-bounds)
- [⚡ Auto Scale Points](#-auto-scale-points)
- [📈 Rise/Fall Colors](#-risefall-colors)
- [🎨 Color Thresholds](#-color-thresholds)
- [👆 Tap Actions](#-tap-actions)
- [🔣 State Map](#-state-map)

## 📖 Reference


### 🧮 Aggregation Functions

Controls how raw data points within each time bucket (interval / hour / date / week / month / year) are combined into a single graph value. Set per-entity via `aggregate_func`.

| Value | Formula | Best for |
|-------|---------|----------|
| `avg` *(default)* | Σ(values) ÷ count — the mean of the readings recorded inside the bucket, each reading counting once however long it stayed valid. Buckets built from long-term statistics (windows over 24 hours, calendar groupings, `data_source: statistics`, a sensor that fell back to statistics) average Home Assistant's period means, which are weighted by time — see [Data Sources and Math](Data-Sources-and-Math#how-avg-differs-between-the-two-sources) | Smooth lines for measurement sensors (temperature, power, humidity) |
| `time_weighted_avg` *(v2026.12.4)* | Σ(value × how long it was valid) ÷ known time in the bucket. A value counts until the next change, also across the edges of the buckets; time in which the sensor was `unavailable` or `unknown` does not count | The true average of sensors that report only when they change: power, setpoints. With 0 and 1 from a [state map](#-state-map) it is the share of time a device was on, from 0 to 1. See [Data Sources and Math](Data-Sources-and-Math#time_weighted_avg-the-average-by-time) |
| `min` | Lowest value in the bucket | Coldest temperature, minimum pressure, etc. |
| `max` | Highest value in the bucket | Peak temperature, max demand |
| `first` | Value at the start of the bucket (earliest) | Opening price, state at midnight |
| `last` | Value at the end of the bucket (latest) | Closing price, current state of a slowly-changing sensor |
| `median` | Middle value when sorted | Noise-resistant center (better than avg for data with outliers) |
| `sum` | Σ(values) | Totals over already-rate quantities (e.g. €/hour pricing × hours). On long-term statistics (a calendar `group_by`, or a window beyond the recorder's retention) `sum` reads Home Assistant's sum/change columns, so it needs a counter (`state_class` total / total_increasing) — a measurement sensor (W, °C, %) has none, draws nothing, and the legend says so *(v4.05)*; use `avg` or `max`, or `change` on its energy counter |
| `delta` | **max − min** | Spread / range — how much the value **fluctuated** inside the bucket |
| `change` | **Σ of positive step differences** | Total **accumulated increase** over the bucket — ideal for monotonic counters (energy meters, water meters) because counter resets (jumps to zero) are ignored. On long-term statistics a counter is read from Home Assistant's own `change` column; a sensor without one (`state_class: measurement` — a `history_stats` hours counter, an uptime sensor) is read from hourly rows (windows up to a year) and the positive steps between its hourly means are summed, so a daily or weekly reset is ignored *(v4.06)* |
| `diff` | **last − first** — signed net change across the bucket | Values where a decrease is real movement rather than a counter reset: ratios, prices, temperatures, `input_number`s. Offered in the editor's Aggregation dropdown as *Diff*. Returns nothing for a bucket with fewer than 2 samples Not for counters that reset (daily energy totals, utility meters): the bucket's first value is the reading carried in from before the reset, so the day after a reset comes out as −(yesterday's closing value) and a pie draws that magnitude — use `change` there. |

#### Worked example — 1-hour bucket with values `[10, 25, 5, 30, 28]` recorded in this order

| Function | Result | How |
|---|---|---|
| `avg` | 19.6 | (10 + 25 + 5 + 30 + 28) / 5 — each reading once, however long it stayed valid |
| `min` | 5 | Smallest |
| `max` | 30 | Largest |
| `first` | 10 | First in time |
| `last` | 28 | Last in time |
| `median` | 25 | Middle of sorted `[5, 10, 25, 28, 30]` |
| `sum` | 98 | 10 + 25 + 5 + 30 + 28 |
| `delta` | 25 | 30 − 5 (max − min) |
| `change` | 40 | Positive step differences only: (10→25 = +15) + (25→5 ignored) + (5→30 = +25) + (30→28 ignored) = 15 + 25 |
| `diff` | 18 | Signed net change: 28 − 10 (last − first) |

*Note: `change` adds up **only the positive jumps** between consecutive points. If your counter goes `0 → 5 → 3 → 8`, the result is `5 + 5 = 10`, not `8`. The `5 → 3` drop is treated as a reset and ignored, the `3 → 8` rise counts.*

#### When your sensor is a counter (`state_class: total_increasing`)

Use `aggregate_func: change` with `group_by: date`, `week`, or `month`. This triggers an additional optimization: the card uses HA's **native `change` field** from long-term statistics, which is both faster and more accurate across counter resets than computing from raw history.

```yaml
entities:
  - entity: sensor.energy_meter
    aggregate_func: change
    graph_type: bar
group_by: date
hours_to_show: 720    # 30 days of daily consumption bars
```

#### When your sensor is not a counter (`state_class: measurement`)

A measurement sensor that climbs and then resets — a `history_stats` "hours this week" sensor, an uptime counter, a daily runtime helper — has no `sum` / `change` columns in long-term statistics, only hourly averages. *(v4.06)* `aggregate_func: change` reads the **hourly** statistics rows for it under a daily, weekly or monthly grouping and adds up only the rises, so the reset is skipped and each bar shows what was added that day:

```yaml
entities:
  - entity: sensor.uptime_week_tv   # history_stats, resets Monday 00:00
    aggregate_func: change
    graph_type: bar
group_by: date
hours_to_show: 168
```

Values can differ from a raw-history chart by a few tenths, because statistics rows hold hourly averages rather than the exact midnight reading; add `data_source: history` to the entity for exact readings within the recorder's retention.

---

### 🕐 Date Formats

Set [`datetime_format`](General-Settings#option-datetime_format) at the card level (editor: X Axis tab → Labels → **Date Format**) to choose how the card writes dates and times. The pattern you pick is printed on **every X-axis label** *(v2026.12.1)* and in the tooltip, extrema and record (`show_timestamp`) times. `system` — **Default** in the editor — keeps the card's own format, which follows your HA profile (12h / 24h is honored). Every other pattern is applied regardless of locale — useful when your dashboard is shared across regions or when you need a more compact display.

```yaml
datetime_format: DD MMM YYYY   # 30-day chart: 04 Nov 2026 · 08 Nov 2026 · 12 Nov 2026 …
```

> **Changed in v2026.12.1:** up to 4.09 a picked Date Format reached only part of the axis — the clock labels, and the day labels only for `DD/MM`, `MM/DD` and weekday patterns; month and year labels never showed it. It is now printed on every axis label. To keep the card's own axis labels and use the pattern only in the tooltip, add `x_axis_datetime_format: system`.

#### The pattern on the X-axis *(v2026.12.1)*

- **Every label prints the pattern** — clock labels, the bold date labels at midnight, and the day, week, month and year labels, each at its own time. `DD/MM HH:mm` on a 24-hour chart reads *02/12 16:00 · 02/12 20:00 · **03/12** · 03/12 04:00 …*; `DD MMM YYYY` on a 30-day chart grouped by day reads *04 Nov 2026 · 08 Nov 2026 …* (Default: *Nov 4 · 8 · 12 …*); `MMM YY` on the date picker's Year view grouped by month reads *Jan 26 · Feb 26 · Mar 26 …* (Default: *Jan · Feb · Mar …*).
- **At midnight only the date** *(v2026.12.2)* — *03/12* already means *03/12 00:00*, so a label at midnight leaves out the time. `DD/MM HH:mm` on a 7-day chart therefore reads *27/11 · 28/11 · 29/11 …*. A pattern without a date, such as `HH:mm`, still prints *00:00*.
- **A pattern that can't tell the labels apart gives way to the card's own labels.** If the pattern would print the same text on two neighbouring labels, it can't tell them apart on that view, so the whole axis shows the card's own labels — exactly what Default shows: `HH:mm` on a 7-day chart (00:00 under every day), `DD/MM` on a 24-hour chart (*02/12 · 02/12 · 03/12 …*), `MM` on a 30-day chart, `ddd` on a 24-hour chart. The check runs again on every redraw — zoom, date picker, interval buttons — so one card can print its pattern on the week view and its own clock labels on a single day. The tooltip keeps the full pattern either way. A pattern that names both the date and the time, such as `YYYY-MM-DD HH:mm`, is printed on every view.
- **Long patterns get fewer labels, never overlapping ones.** The card measures every label at the font size in use (`x_axis_font_size`) and leaves out a label that would come too close to the one before it; with automatic spacing it also picks the label interval from the width of the labels it draws. Hours and days stay evenly spaced, for example every 3 hours or every second day. `DD MMM YYYY` on the date picker's Year view grouped by month can show every second month (*01 Jan 2026 · 01 Mar 2026 · …*) where Default shows all twelve; narrower cards show fewer.
- **A different pattern for the axis.** [`x_axis_datetime_format`](General-Settings#option-x_axis_datetime_format) (YAML only) gives the axis its own pattern, with the same rules, while `datetime_format` keeps formatting the tooltip, extrema and record times. `x_axis_datetime_format: system` keeps the card's own axis labels.

```yaml
datetime_format: DD/MM/YYYY HH:mm   # tooltip, extrema and record times
x_axis_datetime_format: DD MMM      # axis labels only; "system" = the card's own axis labels
```

#### What stays the same

- The tooltip header, the extrema labels, the record time (`show_timestamp`), a comparison's date line in the tooltip and the State Timeline tooltips print the full `datetime_format`, whatever the axis shows. On a chart with bars that fill their whole [period](Layout-and-Appearance#-period-bars) *(v2026.12.3)* the tooltip header names the hovered period and prints the pattern for both of its ends (*05/10 12:00 – 05/10 13:00*); day and week periods print only the date part, and a single day only once (*05/10*). A pattern without a time prints the date once on hourly and multi-hour bars, and one without a date, such as `HH:mm`, only the start on day and week bars (*00:00*). A comparison's date line names its period the same way.
- With [`tooltip_match_axis: true`](General-Settings#option-tooltip_match_axis) the tooltip header follows the axis instead: the axis pattern when the axis prints it, otherwise the card's own short date or time. On a chart with such bars it shows the axis texts of both ends of the period (*12:00 – 13:00*).
- The State Timeline axis, the timestamps at the edges of a zoom selection and the date picker's range label keep their own format.
- While an `auto_scale_rules` rule is active, the rule's own `datetime_format` / `x_axis_datetime_format` take the place of the card-level ones — see [Custom Scale Rules](#-auto-scale-points) below.

#### Smart X-Axis Labels

With **Default** (`system`) — and whenever a pattern gives way — the X-axis uses the card's own labels, which adapt to the visible time range. If the graph spans multiple calendar days, midnight ticks (00:00) display the date (e.g. "28 Mar") instead of the time — making it easy to identify day boundaries at a glance. All other ticks show the time in your profile's 12h / 24h format. This behavior is inspired by ApexCharts.

The number of labels on the X-axis follows their width, which depends on the font size (`x_axis_font_size`) and on the format: short labels such as `HH:mm` fit more of them, long ones such as `DD/MM HH:mm` fewer.

| Value | Example output |
|-------|---------------|
| `system` | **Default** — the card's own labels and formats, following your HA profile |
| `DD/MM` | 24/01 |
| `MM/DD` | 01/24 |
| `DD/MM HH:mm` | 24/01 14:35 |
| `MM/DD HH:mm` | 01/24 14:35 |
| `HH` | 14 |
| `HH:mm` | 14:35 |
| `DD/MM hh:mm A` | 24/01 02:35 PM |
| `MM/DD hh:mm A` | 01/24 02:35 PM |
| `hh:mm A` | 02:35 PM |
| `YYYY-MM-DD` | 2026-01-24 |
| `YYYY-MM-DD HH:mm` | 2026-01-24 14:35 |
| `YYYY-MM` | 2026-01 |
| `MMM YY` | Jan 26 |
| `DD MMM YYYY` | 24 Jan 2026 |
| `DD-MM-YYYY` | 24-01-2026 |
| `MM-YYYY` | 01-2026 |
| `ddd` | Sat (Sa / Cmt …) |
| `dddd` | Saturday |
| `ddd DD MMM` | Sat 24 Jan |
| `ddd DD/MM` | Sat 24/01 |

**Custom patterns** can also be written directly in YAML using these tokens: `dddd` / `ddd` (full / short weekday name, localized), `YYYY` / `YY` (year), `MMMM` / `MMM` (full / short month name, localized), `MM` (month number), `DD` (day), `HH` / `hh` (24h / 12h hour), `mm` (minute), `ss` (second), `A` / `a` (AM/PM). Month names follow the dashboard language — e.g. `MMM YY` shows *Jan 26* in English and *Jan 26* / *Jän 26* in German depending on locale.

> **Weekday names on the X-axis:** `ddd` / `dddd` print the day name in your dashboard language (*Mon* / *Mo* / *Pzt* …). On week and month views every axis label can carry it — `ddd DD MMM` → *Fri 27 Nov · Sat 28 Nov …*, `dddd` on its own → *Friday · Saturday …*. Where two neighbouring labels would show the same name — the clock labels of a single day, or weekly labels that all fall on the same weekday — the axis keeps its own labels and the name stays in the tooltip.

> **Entity-level `datetime_format`:** earlier versions had a per-entity `datetime_format`. It is not used — set the format on the card. A value left on an entity is ignored, and the visual editor removes it whenever it saves the card.

> **Localization:** the card ships with **16 languages** — all renderer tooltip labels (*Peak*, *Low*, *Range*, *Share*, *Progress*, *Level*, *Count*, *Change*, *Altitude*), the Scatter and unknown-chart-mode messages are translated, and the Calendar mode's weekday headers and the Box Plot's month names follow the card language automatically.

---

<a id="-bounds"></a>

### 〰️ Bounds

Both entity-level (`lower_bound`, `upper_bound`) and card-level axis options (`lower_bound`, `upper_bound` for primary; `lower_bound_secondary`, `upper_bound_secondary` for secondary) accept these values:

| Format | Behavior |
|--------|----------|
| `0` | **Hard bound** — axis edge is fixed at this value regardless of data |
| `"~0"` | **Soft bound** — axis prefers this value but expands if data exceeds it |
| `"!0"` | **Limit** *(v2026.12.1)* — axis zooms in on the data, as if the bound were empty, but never goes past this value |
| `"input_number.x"` | **Dynamic bound** — follows the live state of another entity or helper; the chart rescales the moment that helper changes |
| `"~input_number.x"` | **Soft dynamic bound** — the helper's value is a preference, not a lock: data beyond it still expands the axis |
| `"!input_number.x"` | **Dynamic limit** *(v2026.12.1)* — the helper's value is a limit |

For an edge that never moves, set the plain number on the card. In a Timeline chart a plain number on an entity is where the axis starts or ends when the values stay inside it: values beyond it, of this or another entity, still widen the axis. When several entities have a bound, the widest one counts, and a plain number on the card comes before all of them. Gauge, Radial Bar and Radar take the number of the entity as the fixed end of its scale.

> **Limits *(v2026.12.1)*:** they suit values with a natural end, such as 0 and 100 % for humidity or a battery: a quiet day fills the chart, and the axis still never shows 105 %. Readings past a limit are cut off, and `min_bound_range` stays inside the limits. The two ends of an axis can have different kinds of bounds, for example `lower_bound: 0` with `upper_bound: "!100"`. A limit on an entity holds for that entity; another entity on the same axis can take the axis further. In Heatmap and Calendar charts a limit holds for the color scale, in a Scatter chart it only ends the free space around the dots, and Gauge, Radial Bar and Radar read it like the plain number. In YAML the quotes are required: an unquoted `!100` is an error.

> **Bounds from a helper *(new in v4.04)*:** every bound key — [`lower_bound`](General-Settings#option-lower_bound), [`upper_bound`](General-Settings#option-upper_bound), [`lower_bound_secondary`](General-Settings#option-lower_bound_secondary), [`upper_bound_secondary`](General-Settings#option-upper_bound_secondary), [`min_bound_range`](General-Settings#option-min_bound_range), [`min_bound_range_secondary`](General-Settings#option-min_bound_range_secondary) and the per-entity [`lower_bound`](Entity-Settings#option-lower_bound) / [`upper_bound`](Entity-Settings#option-upper_bound) — takes an entity ID wherever it takes a number. Point them at an `input_number` for a slider that stretches the axis from the dashboard, or at an `input_select` for named preset ranges. The rescale is instant and local: every card pointing at that helper redraws together, with no trip back to the database. A state that isn't a number gives the edge back to the card — an `Auto` option in an `input_select`, or a helper that goes `unavailable`, returns that edge to auto-scale, so one preset can mean *"let the card decide"*. See [Dynamic Y Axis Bounds](Examples#-dynamic-y-axis-bounds).

#### Y Axis Tick Control

Use `y_axis_ticks` to control how many divisions appear on the Y axis. The axis range is automatically snapped to clean round numbers so labels always look tidy.

```yaml
type: custom:statistics-graph-chart-card
lower_bound: 40
upper_bound: 100
y_axis_ticks: 6
entities:
  - entity: sensor.cpu_temperature
```

This produces labels at **40, 50, 60, 70, 80, 90, 100** — similar to setting `tickAmount: 6` in Apex Charts or an interval of 10 in Excel.

**Two axes with different divisions** *(v2026.12.4)* — the numbers of the right axis stand at the same heights as those of the left axis, so that both share the grid lines. If the two ranges need different steps, give the right axis its own number with `y2_axis_ticks`:

```yaml
type: custom:statistics-graph-chart-card
show_y2_axis: true
lower_bound: 0
upper_bound: 24
lower_bound_secondary: 0
upper_bound_secondary: 60
y_axis_round_ticks: false     # divide both ranges exactly
y_axis_ticks: 4               # left: 0, 6, 12, 18, 24
y2_axis_ticks: 6              # right: 0, 10, 20 … 60
entities:
  - entity: sensor.heat_pump_runtime
  - entity: sensor.outdoor_temperature
    y_axis: secondary
```

The grid lines stay with the left axis. With `y_axis_round_ticks: true` (the default) the right axis picks round numbers of its own, about as many as you ask for.

> **Editor:** Chart Settings → **Y Axis** tab → **Y2 Axis Ticks**, beside *Y Axis Ticks*.

---

### ⚡ Auto Scale Points

When using the interval picker to switch between time ranges (1H → 7D → 90D), the default `points_per_hour` and `group_by` can be too dense for long periods or too sparse for short ones. Enable `auto_scale_points` to let the card pick a sensible bucket size automatically based on the visible window.

```yaml
type: custom:statistics-graph-chart-card
auto_scale_points: true
show_interval_picker: true
hours_to_show: 24
entities:
  - entity: sensor.power_consumption
  - entity: sensor.solar_production
  - entity: sensor.grid_export
```

The card chooses both bucket size and `group_by` from a fixed table, optimized to keep around 100 visible points at every zoom level:

| Visible window | Bucket | One point every |
|----------------|--------|-----------------|
| < 1 hour | interval | 1 min |
| ≤ 4 hours | interval | 5 min |
| ≤ 12 hours | interval | 15 min |
| ≤ 48 hours | interval | 30 min |
| ≤ 6 days | hour | 1 hour |
| ≤ 59 days | date | 1 day |
| ≤ 180 days | week | 1 week |
| > 180 days | month | 1 month |

Windows shorter than an hour also read raw history for sensors that report every few seconds, and the time axis labels them every 5 or 10 minutes. Statistics-only entities (`statistic_id`) stay at 5-minute rows, and a card that also shows a `statistic_id` entity reads 5-minute statistics for all its sensors, so it stays at 5-minute points.

The day bands compare on *rounded* days, so a DST-shortened 167-hour "7 day" window still lands in the daily band.

> **Note:** Entity-level `points_per_hour` overrides are not affected — only entities inheriting the card-level value are scaled.

**Safe fallback for advanced setups.** When any entity uses `offset`, `forecast_horizon`, `data_attribute` (attribute-based forecast data) or `solar_forecast`, Auto-Scale steps aside and keeps your configured `points_per_hour` and `group_by` exactly as-is. These features create their own time windows that don't align with automatic re-bucketing, so the card stays out of the way to avoid breaking them.

#### Custom Scale Rules (`auto_scale_rules`) *(new in v3.26)*

Auto Scale can also follow **your** thresholds instead of the built-in table. Each rule says: *when the visible period is up to N hours, use this Group By* (and optionally a Points/Hour). Only active when `auto_scale_points: true`.

```yaml
type: custom:statistics-graph-chart-card
auto_scale_points: true
auto_scale_rules:
  - up_to_hours: 28        # up to ~a day → hourly buckets
    group_by: hour
  - up_to_hours: 56        # up to ~two days → 2-hour buckets
    group_by: 2h
  - up_to_hours: 8784      # up to a year → monthly buckets
    group_by: month
entities:
  - entity: sensor.power_consumption
```

| Rule field | Type | Default | Description |
|---|---|---|---|
| `up_to_hours` | number | *required* | The rule applies when the visible period is up to this many hours. |
| `group_by` | string | `interval` | Bucketing to use — same values as the main `group_by`: `interval`, `hour`, `2h`, `3h`, `4h`, `6h`, `12h` (any `Nh` works, e.g. `5h`), `date`, `week`, `month`, `year`, `raw`. `day` is accepted as an alias of `date`. |
| `points_per_hour` | number | `null` | Optional bucket density for this rule — only meaningful with `group_by: interval`. The editor offers the standard divisor-of-60 presets. |
| `x_axis_interval` | string | `null` | Optional X-axis tick interval **while this rule is active** (same syntax as the card-level option, e.g. `4h`). YAML only. *(v3.29)* |
| `x_axis_datetime_format` | string | `null` | Optional X-axis label pattern **while this rule is active** (same tokens and rules as the card-level option, e.g. `MMM` on the month rule, `ddd DD` on the day rule; `system` keeps the card's own axis labels). YAML only. *(v3.34)* |
| `datetime_format` | string | `null` | Optional date/time format **while this rule is active** (same patterns as the card-level option, e.g. `HH:mm`): printed on the axis labels *(v2026.12.1)* and in the tooltip; a rule `x_axis_datetime_format` takes over the axis. YAML only. *(v3.29)* |

**Presentation follows the active rule** *(v3.29)*: while a rule rescales the chart, the card-level `x_axis_interval`, `datetime_format` and `x_axis_datetime_format` are suspended — they were tuned for your base scale, and keeping them left a Day view with a near-empty axis and time-less tooltips ([#308](https://github.com/cataseven/Statistics-Graph-Chart-Card/issues/308)). Automatic ticks, the card's own axis labels and locale date+time formatting take over, unless the rule provides its own overrides above. Because the card-level `datetime_format` is suspended as well, a rule that sets only `x_axis_datetime_format` leaves the tooltip on the locale format — add `datetime_format` to that rule to keep your tooltip pattern on those views:

```yaml
auto_scale_rules:
  - up_to_hours: 28
    group_by: hour
    x_axis_datetime_format: HH:mm   # axis labels while this rule is active
    datetime_format: DD/MM HH:mm    # tooltip; without it the tooltip falls back to the locale format here
```

**How the rules resolve:**

- The **smallest matching threshold wins** — with the rules above, a 30-hour view matches the `56` rule, not the `8784` one.
- **Leave a small buffer above nominal periods** (the examples use `28` for "a day"): a DST fall-back day is 25 hours, and `up_to_hours: 24` would skip your hourly rule exactly that day.
- A rule that **mirrors your base scale** (same `group_by` as the card, no `points_per_hour` or presentation overrides) doesn't count as a rescale — your explicit axis settings stay in force on those views. *(v3.29)*
- A period **beyond every threshold** falls back to the built-in auto-scale table above.
- An **empty or absent** list means pure built-in behavior — exactly as before.
- **Date-picker aware.** A full month or year selection matches by its **nominal** length even while the period is still running — pick a year in July and the `8784` rule still applies, exactly like the built-in auto scale.
- The **same safety guard** applies: when any entity uses `offset`, `forecast_horizon`, `data_attribute` or `solar_forecast`, the configured `group_by` is kept untouched.

**Editor:** with Auto Scale on, a **Custom Scale Rules** list appears — an **Add Rule** button adds rows with *Up to (hours)*, *Group By* (the same options as the main Group By select), and a *Points/Hour* dropdown that is enabled only for Interval rules.

---

### 📈 Rise/Fall Colors

Colors each graph segment based on its slope relative to the previous point. Unlike color thresholds (which react to the value itself), rise/fall coloring reacts to *direction of change* — making it easy to spot momentum shifts at a glance. Every point is compared with the one before it, so fewer points (`points_per_hour`, `group_by`) make the colors calmer. A color you leave out is the color of the entity.

```yaml
rise_fall_colors:
  enabled: true
  increase: "#2ecc71"   # color when value is rising
  decrease: "#e74c3c"   # color when value is falling
  stable: "#95a5a6"     # color when value is flat
```

> ⚠️ Cannot be combined with `color_thresholds` on the same entity.

---

### 🎨 Color Thresholds

```yaml
color_thresholds:
  enabled: true
  direction: vertical    # vertical or horizontal
  transition: smooth     # smooth or hard
  relative: false        # true: the values are percentages, see below (v2026.12.1)
  values:
    - value: 0           # at or above this value → use this color
      color: "#3498db"
    - value: 20
      color: "#2ecc71"
    - value: 35
      color: "#e74c3c"
```

Thresholds are sorted by value automatically. The color of the lowest threshold applies to everything below it.

Each `value` and `color` also accepts an entity reference — `sensor.x` (state) or `sensor.x.attribute` (attribute, nested paths supported) — so thresholds can track live entities and update as those change.

Setting `color: threshold`, `state_color: threshold`, `icon_color: threshold`, or `point_colors: threshold` on the entity makes those elements also reflect the threshold color.

**`direction`** controls which axis the colors are painted along:
- `vertical` *(default)* — Y-axis gradient. Colors map to value height on the chart.
- `horizontal` — per-segment coloring along the time axis. Each segment gets the color of its data value.

**`transition`** controls how color changes between bands:
- `smooth` — gradual interpolation as values pass through thresholds
- `hard` — instant color switch exactly at the threshold value

Heatmap and Calendar cells follow `transition` too *(v4.09)*; set `transition: hard` to keep their stepped look of earlier versions.

**`relative: true`** *(v2026.12.1)* turns the values into percentages: `0` is the lowest value on the chart, `100` the highest and `50` halfway between the two. The same thresholds then fit a cheap day and an expensive one:

```yaml
color_thresholds:
  enabled: true
  relative: true
  values:
    - value: 0             # the lowest value on the chart
      color: "#4caf50"
    - value: 50            # halfway between the two
      color: "#ffeb3b"
    - value: 100           # the highest value on the chart
      color: "#f44336"
```

| Chart | `0` | `100` |
|---|---|---|
| Timeline, sparkline | the entity's lowest value in view | its highest value in view |
| Heatmap, Calendar | the lowest cell, or `lower_bound` | the highest cell, or `upper_bound` |
| Pie, Polar Area, Ranking | the lowest entity on the chart | the highest entity on the chart |
| Gauge, Radial Bar, Radar | `lower_bound` (default 0) | `upper_bound` (default 100) |

The colors adapt when you zoom, pick another period or new data arrives. One extreme value shifts all of them, and so does today's unfinished bar on a daily energy chart. The state row uses the same scale. [State Timeline slices](General-Settings#option-state_timeline_bucket) ignore the option: their thresholds are percentages already. Editor: **Colors** tab → *Color Thresholds* → *Relative (%)*.

> ⚠️ Cannot be combined with `rise_fall_colors` on the same entity.

---

### 👆 Tap Actions

| Action | Description |
|--------|-------------|
| `none` | No action *(default)* |
| `more-info` | Open entity detail dialog |
| `navigate` | Navigate to a dashboard path (requires `navigation_path`) |
| `url` | Open an external URL (requires `url_path`) |
| `toggle` | Switch the entity on or off |
| `perform-action` | Run a Home Assistant action (requires `perform_action`, optional `target` and `data`). The older `call-service` with `service` and `service_data` works too |

---

### 🔣 State Map

Maps non-numeric state strings to integer values for graphing. Order determines the number (0-based index). Each entry takes a `value` plus an optional `label` and an optional `color`. The Y-axis automatically shows the original state names (or the `label`) instead of the numeric index, and `color` sets the segment colour in `state_timeline` mode and the band colour of a `graph_type: state_strip` entity *(v4.03)* (it also drives the state row tint when `state_adaptive_color` is on).

```yaml
state_map:
  - value: "off"             # → 0, axis shows "off"
  - value: "idle"            # → 1, axis shows "idle"
  - value: "on"              # → 2, axis shows "on"
```

With optional friendly labels:

```yaml
state_map:
  - value: "off"
    label: Stopped           # axis shows "Stopped"
  - value: "on"
    label: Running           # axis shows "Running"
```

The state row always displays the original string (or label if provided), not the number.

> ⚠️ State values are case-sensitive and must match exactly what HA reports (always lowercase for `binary_sensor`).
> Auto-detected for `binary_sensor`, `input_boolean`, and `input_select` entities — no `state_map` needed in step mode.
