# Layout and Appearance

## Jump to

- [📐 Sections Auto-height](#-sections-auto-height)
- [🕒 Y-Axis Label Formats](#-y-axis-label-formats)
- [👁️ Y2 Axis Visibility](#-y2-axis-visibility)
- [↕️ Independent Y-Axis](#-independent-y-axis)
- [📊 Stacked Mode](#-stacked-mode)
- [📑 Chart Pages](#-chart-pages)
- [🔄 Invert Bars (Butterfly Charts)](#-invert-bars-butterfly-charts)
- [📊 Period Bars](#-period-bars)
- [🏷️ Data Labels](#-data-labels)
- [✨ Sparkline Mode](#-sparkline-mode)
- [🔋 Battery Icon](#-battery-icon)
- [🏷️ Compact Legend](#-compact-legend)
- [📊 Per-Entity Legend Stats](#-per-entity-legend-stats)
- [⬇️ State Row Position](#-state-row-position)

<details>
<summary><strong>📐 Sections Auto-height</strong></summary>
<a id="-sections-auto-height"></a>

In Home Assistant's **Sections** view the card now reports proper grid sizing — the "does not fully support resizing" warning is gone, and you can resize it from the card's Layout tab.

By default `height` is a fixed pixel value (`150`). Set it to `auto` to make the chart fill the grid cell it is given instead:

```yaml
type: custom:statistics-graph-chart-card
height: auto          # fill the cell; size the card from the Layout tab
entities:
  - entity: sensor.power
```


### Behavior

- A numeric `height` (e.g. `300`) still pins the graph to that many pixels, exactly as before.
- With `height: auto` the chart grows and shrinks to match the grid cell — drag the card's resize handle (or set `grid_options` rows) in the Layout tab. Handy for lining a chart up with a neighbouring card's height.
- In a **Panel** view *(v4.03)* a timeline chart (the default lines/bars/areas mode) with `height: auto` fills the whole view on its own — no `grid_options` needed — and follows the browser window in both directions, shrinking as well as growing. Other chart modes keep their natural size in a panel unless you give them `grid_options` rows.
- In a **Masonry** view, or inside a stack card, nothing gives the card a height to fill, so `height: auto` falls back to a 200 px chart. Use a numeric `height` there.
- A **sparkline** card with `height: auto` *(v4.09)* does not reserve that 200 px chart area under its rows. In a Sections cell with a fixed row count it fills the cell — rows at the top and, on a card with chart pages, the page strip at the bottom edge — and if its rows need more room than the cell, the card grows with them rather than cutting a row (raise `rows` in the Layout tab; two sparklines need about 126 px, `card_padding: 12` fits them into two rows). With `rows: auto`, in Masonry and in stacks it is exactly as tall as its rows.
- State strips *(v4.03)* — entities with `graph_type: state_strip` — are drawn inside the card's existing height, so the curve area shrinks a little for each strip row. Raise `height` (or `state_strip_height`, default `16`) to taste; `state_strip_labels: false` hides the state names drawn inside the bands. See [`graph_type`](Entity-Settings#option-graph_type).

### Editor

The **Height** field accepts a number or the word `auto`. Leaving it empty is treated as `auto`.

</details>

<details>
<summary><strong>🕒 Y-Axis Label Formats</strong></summary>
<a id="-y-axis-label-formats"></a>

Render axis values as durations or with a custom template instead of plain numbers. The format follows the entity everywhere: axis ticks, tooltips, data labels, the state row and the average-line label.


### Duration shorthands

```yaml
y2_axis_format: h:mm    # 5400 → 1:30
duration_unit: s        # raw unit: s (default) / ms / min / h
```

| Format | `5400` becomes |
|---|---|
| `h:mm` | `1:30` |
| `h:mm:ss` | `1:30:00` |
| `mm:ss` | `90:00` |
| `d h:mm` | `1:30` — and `90000` becomes `1d 1:00` |

### Templates

```yaml
y_axis_format: "{fixed(value/1000,1)} kW"     # 2350 → 2.4 kW
y2_axis_format: "{floor(value/3600)}:{pad2(floor(value%3600/60))}"
```

Templates accept numbers, `value`, `+ - * / %`, parentheses and the functions `floor`, `ceil`, `round`, `abs`, `min`, `max`, `sqrt`, `pad2(x)`, `pad(x,width)`, `fixed(x,decimals)`. No JavaScript is executed — invalid formats are simply ignored and the axis falls back to plain numbers.

### Editor

Chart Settings → Y Axis → Labels → **Y Tick Format / Y2 Tick Format / Duration Unit**.

</details>

<details>
<summary><strong>👁️ Y2 Axis Visibility</strong></summary>
<a id="-y2-axis-visibility"></a>

The primary (left) and secondary (right) Y axis labels can be toggled independently:

```yaml
show_y_axis: true       # primary — left side
show_y2_axis: false     # secondary — right side hidden
entities:
  - entity: sensor.temperature
    y_axis: primary
  - entity: sensor.humidity
    y_axis: secondary     # still plotted, just no labels on right
```


Useful when the secondary axis labels are distracting or when you want to maximize horizontal graph space. Both entities continue to be plotted against their respective axes — only the labels are hidden.

</details>

<details>
<summary><strong>↕️ Independent Y-Axis</strong></summary>
<a id="-independent-y-axis"></a>

Overlay sensors with completely different units on a single graph for trend comparison. Each `independent` entity gets its own hidden scale based on its data's min/max range. No axis labels are shown — only the visual trend matters.

```yaml
entities:
  - entity: sensor.temperature
    y_axis: primary          # Left axis, shared scale, visible labels
    color: "#ff4757"
  - entity: sensor.humidity
    y_axis: secondary        # Right axis, shared scale, visible labels
    color: "#378ADD"
  - entity: sensor.illuminance
    y_axis: independent      # Own hidden scale: 0–10000 lux
    color: "#f39c12"
  - entity: sensor.pressure
    y_axis: independent      # Own hidden scale: 980–1020 hPa
    color: "#2ecc71"
```


There is no limit on the number of independent entities. Each one is scaled individually. Primary and secondary entities continue to share their respective axis scales.

The *Y Axis* dropdown stays visible in **every** chart mode, not just Timeline — besides picking the axis a series is drawn against, it also decides which tick format applies to that entity: `y_axis: secondary` makes `y2_axis_format` govern the entity's numbers everywhere (axis, tooltip, data labels, state row, legend), and every other value uses `y_axis_format`. That is why the v3.32 editor — which otherwise hides options that do nothing for the selected chart mode, down to the individual field, collapsing headings and tabs as they empty — keeps this one on screen in all 14 modes. Hidden options are never dropped: they keep their YAML value and come back when you switch modes.

> **Editor:** Per-entity → **Basic** tab → *Y Axis* dropdown → "Independent"

</details>

<details>
<summary><strong>📊 Stacked Mode</strong></summary>
<a id="-stacked-mode"></a>

Card-level `stacked: true` stacks entities on top of each other (Timeline mode only). Bar entities stack vertically. Line/area entities stack as bands. Entities on the same Y axis and graph type are stacked together. The tooltip shows a "Total" row.

A series that is zero for a while is not drawn over that stretch: its outline and fill would only retrace the edge of the series underneath, so that edge keeps its own colour. A series that starts from zero or drops back to it does so on its own side of the zero line. Zero readings still count for the stack, the tooltip and the Total, a single reading between zeros is still drawn, and `show_points` still marks every reading. While every stacked series is zero, the first series in the list draws the zero line.

```yaml
stacked: true
entities:
  - entity: sensor.solar_production
    color: "#f39c12"
  - entity: sensor.grid_import
    color: "#e74c3c"
  - entity: sensor.battery_discharge
    color: "#3498db"
```

**Bar corners** *(v4.03)*: in a stacked chart only the outer end of each stack is rounded (its top, or its bottom for a negative stack) — the segments below stay square, so the stack reads as one bar; a stack with a single bar series keeps all four corners. Card-level `bar_corner_radius` (default `null` = automatic: up to 5 px, and never more than half the bar's width or height) sets the radius in pixels yourself; `0` gives square corners. Timeline mode only — in the editor it sits in the X Axis tab, below Bar Spacing.

<a id="mixing-stacked-and-unstacked-entities-v407"></a>

### Mixing stacked and unstacked entities *(v4.07)*

The card-level toggle is only the default — each entity can override it with its own [`stacked`](Entity-Settings#option-stacked). `stacked: false` on a stacked card takes that entity out of every stack: it is drawn exactly as on a card that is not stacked (a plain line or area, or a bar from the zero line in a slot of its own beside the stacked columns), it keeps its own Y range instead of the stack total, and its data labels sit above the bar again. The classic case is room temperatures as plain lines on the primary axis next to valve positions stacked as bars on the secondary axis:

```yaml
stacked: true
show_y2_axis: true
entities:
  - entity: sensor.living_room_temperature
    stacked: false                 # plain line on Y1
  - entity: sensor.bedroom_temperature
    stacked: false
  - entity: sensor.living_room_valve
    graph_type: bar
    y_axis: secondary              # the valves stack on Y2
  - entity: sensor.bedroom_valve
    graph_type: bar
    y_axis: secondary
  - entity: sensor.bathroom_valve
    graph_type: bar
    y_axis: secondary
```

The inverse works too: on a card without `stacked: true`, the entities that set `stacked: true` stack with each other (grouped by `stack_group`, `y_axis`, `graph_type`, `group_by` and `invert` as always) while everything else stays as it is:

```yaml
entities:
  - entity: sensor.living_room_temperature   # plain line
  - entity: sensor.living_room_valve
    graph_type: bar
    y_axis: secondary
    stacked: true                             # these three stack
  - entity: sensor.bedroom_valve
    graph_type: bar
    y_axis: secondary
    stacked: true
  - entity: sensor.bathroom_valve
    graph_type: bar
    y_axis: secondary
    stacked: true
```

An unset entity `stacked` follows the card, so existing cards look exactly as before. [`stack_group`](Entity-Settings#option-stack_group) still only names the group — on its own, without the card's or the entity's `stacked: true`, it does nothing. [Comparison ghosts](Time-History-and-Comparison#-period-comparison) inherit their main entity's setting, the tooltip's per-group totals only add up the entities that are actually stacked, and the grand *Total* also counts the listed entities that are not stacked. The key accepts a `{{ }}` [template](Templates) like the card-level switch.

<a id="-stacked-groups"></a>

### Stacked Groups

By default, all bar entities stack into a single column. Use `stack_group` to create **named groups** — entities within the same group stack on top of each other, while different groups sit side by side.

```yaml
stacked: true
group_by: date
entities:
  - entity: sensor.solar_production
    graph_type: bar
    stack_group: energy
    color: "#2ecc71"
  - entity: sensor.grid_import
    graph_type: bar
    stack_group: energy
    color: "#e74c3c"
  - entity: sensor.cost_peak
    graph_type: bar
    stack_group: cost
    color: "#f39c12"
  - entity: sensor.cost_offpeak
    graph_type: bar
    stack_group: cost
    color: "#3498db"
```

This renders two side-by-side bar groups per time slot: an "energy" stack (solar + grid) and a "cost" stack (peak + off-peak). Backward compatible — if no `stack_group` is set, all entities stack together as before.

**Per-group tooltip totals.** With [`tooltip_stacked_total: true`](General-Settings#option-tooltip_stacked_total) (the default), the tooltip shows a separate total for each named group — labelled with the group name (e.g. *"energy Total"*, *"cost Total"*) — so you can read each stack's sum at a glance. A group that lists only one value gets no total row. The option is independent of [`show_tooltip_total`](General-Settings#option-show_tooltip_total), which switches the grand Total of all entities: with both on, the tooltip shows both, and `show_tooltip_total: false` alone does not hide the group totals. The per-group rows appear only when there are two or more stack groups; entities without a group count only in the grand Total. A daily, weekly, monthly or yearly bar is left out of its group's total when the group also has entities with a finer grouping, such as a daily bar among hourly ones.

> **Editor:** Per-entity → Graph tab → *Stacked* dropdown (Inherit / On / Off) *(v4.07)*, with the *Stack Group* text field next to it (shown while the entity is stacked: the card's Stacked toggle on and Inherit, or the dropdown set to On). The two totals: Chart Settings → **Overlay** tab → *Tooltip* → *Tooltip Total* and *Stacked Group Totals*

</details>

<details>
<summary><strong>📑 Chart Pages</strong> <em>(v4.08)</em></summary>
<a id="-chart-pages"></a>

### Chart pages — several charts in one card *(v4.08)*

One card, several charts. Give entities a [`graph_group`](Entity-Settings#option-graph_group) and the card draws every group on a **page** of its own — entities that share a name are drawn together, entities without one stay on the main page — with a small strip directly under the graph to switch between them: a dot per page, with ‹ and › right beside the dots. Three temperature sensors in a *Climate* group next to an ungrouped power sensor make two pages: the power bars on the main page, the three temperatures on the *Climate* page.

```yaml
type: custom:statistics-graph-chart-card
card_header: Living Room
hours_to_show: 24
entities:
  - entity: sensor.house_power              # no graph_group → the main page
    graph_type: bar
  - entity: sensor.living_room_temperature
    graph_group: Climate                    # these three share the "Climate" page
  - entity: sensor.bedroom_temperature
    graph_group: Climate
  - entity: sensor.kitchen_temperature
    graph_group: Climate
```

How the pages come together:

- **The main page** holds every entity without a `graph_group` (or with an empty one). The strip shows no names — only a dot per page; hover a dot (or let a screen reader read it) for the group name, `Page N` for the main page.
- **Order** follows the first appearance in `entities` — the dots run in that order. The card opens on the first page — the page of the first entity in the list, so put an ungrouped entity first to open on the main page. Spelling counts: `Climate` and `climate` are two pages; spaces around the name are ignored.
- **Switching** is done with the strip: click or tap ‹ or › (they stop at the first and last page), click or tap a dot, or focus a dot and press Enter or Space. The dots and the two arrows form one compact group in the middle of the strip, so nothing moves as you page through, whatever the group names. Pages turn only from the strip — dragging inside the plot zooms, as on every other card, and the touch gestures (tooltip, long-press zoom, pinch, pan of a zoomed chart) work as usual. The card remembers the page you picked until the dashboard is reloaded.
- **Legend and state row.** The [compact legend](#-compact-legend), the [per-entity statistics legend](#-per-entity-legend-stats) and the state rows list the entities of the page on screen — turning the page swaps the live values along with the chart. When the pages hold different numbers of entities, the number of state rows, and with it the height of the card, changes from page to page.
- **Shared by every page:** the date, interval and resolution pickers, zoom and pan, crosshair pins, the scroll position, card-level bounds and annotations, [tooltip / zoom / scroll sync](Multi-Card-Sync). Switching pages only changes what is drawn — nothing is fetched again.
- **Export.** CSV writes every entity of every page; the chart PNG is the page on screen; the card PNG leaves the page indicator out.
- **Every chart mode.** Pages work on a Timeline card as on a pie, ranking, gauge, heatmap or state timeline — each page draws the chart of its own entities (heatmap and calendar draw their first entity, so a page per entity gives one heatmap per page) — and on a [sparkline](#-sparkline-mode) card, where the page strip sits under the rows.
- A card where no entity sets `graph_group` is exactly as before: no indicator, nothing else changes.

Good to know:

- All pages share one `chart_mode`, one `height` and the card-level Y bounds — a page cannot have a chart type or size of its own.
- The page strip is about 20 px tall and sits directly under the plot, never over the x-axis dates: ‹, a dot per page and › as one group in the middle. With a numeric `height` a paged card is therefore about 22 px taller than the same card without pages; with `height: auto` in a Sections grid or a Panel view the card keeps the size of its cell and the plot gives up that strip instead.
- Entities on different pages are never drawn together, so they cannot stack: [`stack_group`](Entity-Settings#option-stack_group) only arranges the stacks *within* a page. [Comparison ghosts](Time-History-and-Comparison#-period-comparison), moving averages, `ref_entity` results and other series derived from an entity stay on that entity's page.
- Not [templatable](Templates) — `{{ }}` is not evaluated in a group name.

> **Editor:** Per-entity → Graph tab → *Graph Group* text field, right under *Stacked* / *Stack Group*, in every chart mode. Leave it empty to keep the entity on the main page — an empty field writes no YAML.

</details>

<details>
<summary><strong>🔄 Invert Bars (Butterfly Charts)</strong></summary>
<a id="-invert-bars-butterfly-charts"></a>

Per-entity `invert: true` draws bars downward from the zero line. Tooltip, state row, and extrema labels show positive values. Combined with `stacked: true`, creates butterfly charts for energy import/export, network in/out, and similar comparisons.


```yaml
stacked: true
entities:
  - entity: sensor.grid_import
    graph_type: bar
    aggregate_func: change
    color: "#f39c12"
    name: Import
  - entity: sensor.grid_export
    graph_type: bar
    aggregate_func: change
    invert: true
    color: "#3498db"
    name: Export
```

Inverted entities automatically form their own stacking group — normal bars stack upward from zero, inverted bars stack downward independently. The Y-axis expands symmetrically to accommodate both directions.

When used with **line or area charts** (not just bars), the fill correctly stops at the zero baseline: mirrored lines fill upward to zero, normal lines fill downward to zero, and series that cross zero get a clean positive/negative split.

`invert` flips the sign of the value in the shared data pipeline, so it is **not** timeline-only: in **Waterfall** it turns the entity into a subtraction step (see [Waterfall](Chart-Modes#-chart-modes)), and it applies in every other chart mode too.

> **Editor:** Per-entity → **Advanced** tab → *Invert (Mirror)* checkbox (next to *Fixed Value*)

</details>

<details>
<summary><strong>📊 Period Bars</strong> <em>(v2027.01.1)</em></summary>
<a id="-period-bars"></a>

Bars fill the whole period they stand for, like the bars on Home Assistant's Energy dashboard: with `group_by: hour` the 12:00 bar stands between the 12:00 and 13:00 labels, and the tooltip names that hour. This works without any setting when the card is grouped by hour, several hours, day or week (month and year bars fill their month or year anyway):

```yaml
type: custom:statistics-graph-chart-card
graph_start: day
show_full_period: true
group_by: hour
entities:
  - entity: sensor.grid_import
    aggregate_func: change
    graph_type: bar            # the 12:00 bar fills 12:00 – 13:00
  - entity: sensor.outdoor_temperature
    y_axis: secondary          # the line meets each bar in its middle
```

- **Groupings:** the card's `group_by` set to `hour`, `2h` … `24h`, `date` or `week`, also when Auto Scale or the Group By picker chooses one of them. Set it on the card: a bar with only its own [`group_by: hour`](Entity-Settings#option-group_by), on a card with the default grouping, stays centered on its start time. With `3h` the 12:00 bar spans 12:00 – 15:00, a `date` bar runs from midnight to midnight, and a `week` bar from the first day of the week to the next, following Home Assistant's "First day of the week" setting. A period with a clock change keeps its real length, so that day's bar is 23 or 25 hours wide. [`bar_spacing`](General-Settings#option-bar_spacing) stays as a gap inside the period, several bar entities share the period side by side, and stacked bars fill it. A `year` chart that also holds an attribute array, a solar forecast, a fixed value or a `state_map` row is drawn to scale; there the year bars follow `period_bars` like the others.
- **Lines and steps:** lines, areas, dots, data labels, min/max markers, range bands and moving averages of the same grouping sit in the middle of their period, so a line meets its bar in the middle. A `step` next to the bars covers its bar from edge to edge, so on an hourly chart it runs from one hour label to the next; when lines or areas are stacked together with a step, they stay at the start of the period, where the step begins. Attribute rows and statistics that lie between the starts of the periods count for the period they fall in: on a `date` card a forecast stamped 13:00 belongs to its day (a `step` keeps the times of its rows). On `date` and `week` charts every bar of a list fills its own day or week, also when the list skips days. On hourly charts, attribute, forecast or statistics data that is coarser than its grouping, such as daily forecast values on an hourly card, stays at its own times, and so does a line whose rows are finer than the periods, such as hourly prices on a `3h` card. A line, area or step with its own coarser `group_by`, such as a `date` line on an hourly card, is not affected.
- **One layout per card:** if a bar entity has rows that are finer than the card's grouping, such as hourly prices as bars on a `3h` card, all bars of that card are centered on their start time, as with `period_bars: false`.
- **Labels:** the clock labels stay on the hour boundaries between the bars, and with bars of 2, 3, 4, 6, 8 or 12 hours their step fits the bars: for example every 3, 6 or 12 hours on a `3h` card, or every hour where there is room. On `date`, `24h` and `week` charts the day and week labels sit under the middle of their bar, like the month labels, and their tick marks and grid lines move with them.
- **Axis and now line:** the axis shows the running period of the card's `group_by` whole, so a rolling 24-hour chart grouped by hour runs on to the end of the current hour, and the now line stands at the exact current time, inside the running bar. An hourly bar of an energy sensor (`aggregate_func: change`) usually appears when its hour is over, because Home Assistant's hourly statistics hold only finished hours; a chart with only such bars ends at now and has no now line. On `date` and `week` charts the current day or week has its place even before its first value. A rolling chart that draws nothing but bars starts with its first whole bar; with a line, an area or a state strip in it, it starts with its time window. A `fixed_value` line crosses the whole chart and does not count here. A bar with its own coarser `group_by`, such as a `3h` bar on an hourly card, does not widen the axis: it stops at the edge of the chart.
- **Tooltip:** hovering anywhere in a period, the gap between two bars included, shows that period, and the header names it: *Oct 5, 12:00 – 13:00* for an hour (*Oct 5, 23:00 – 00:00* for the last one of the day), *Oct 5* for a day, *Oct 5 – Oct 11* for a week, *2026* for a year; when periods of different lengths meet under the pointer, the header names the shortest. A [`datetime_format`](General-Settings#option-datetime_format) is printed for both ends, *05/10 12:00 – 05/10 13:00* (on day and week bars only its date part), and only once when both ends read the same; a pattern without a time, such as `DD/MM`, prints the date once on hourly and multi-hour bars (*05/10*), and one without a date, such as `HH:mm`, only the start on day and week bars (*00:00*). With [`tooltip_match_axis: true`](General-Settings#option-tooltip_match_axis) the header uses the axis texts: *12:00 – 13:00*.
- **Highlight, pins and sync:** [`period_highlight`](General-Settings#option-period_highlight) shades the whole period, from one hour label to the next on an hourly chart. A crosshair pin names its period in the pinned header, and with two pins the header names both. With [`tooltip_sync`](General-Settings#option-tooltip_sync) the other cards land in the same period, and a card with finer values, such as an hourly line beside daily bars, follows the pointer inside it. Brush zoom works on the axis as drawn, and a selection covers whole periods: the bars under its two ends stay whole.
- **Times:** the CSV export, extrema and record times and the state row keep the start of the period.
- **Not affected:** bars of the default grouping (`group_by: interval`, sized by [`points_per_hour`](General-Settings#option-points_per_hour)) and `raw` bars, which are centered on their start time; month and year bars, which fill their month or year anyway (for one exception see *Groupings*); charts that draw no bar (only lines or candlesticks, or the bar entity has `show_graph: false` or is on another chart page); and the other modes (Scatter, State Timeline, Sparkline …).

### Centered bars: `period_bars: false`

If you prefer the 12:00 bar on the 12:00 label, add [`period_bars: false`](General-Settings#option-period_bars) to the card. Hourly, multi-hour, daily and weekly bars are then centered on the start of their period; month and year bars stay as they are. Only the drawing and the tooltip header change, the values stay the same. One exception: [solar forecast](Data-Sources-and-Math#-energy-dashboard-solar-forecast) values between the full hours are then shown at their own time instead of being added to their hour.

```yaml
type: custom:statistics-graph-chart-card
group_by: hour
period_bars: false             # default true = bars fill their whole period
entities:
  - entity: sensor.grid_import
    aggregate_func: change
    graph_type: bar            # the 12:00 bar sits on the 12:00 label
```

> **YAML only:** the editor has no switch for this option. It keeps a `period_bars: false` you have written, and removes `period_bars: true` when it saves the card, because that is the default.

</details>

<details>
<summary><strong>🏷️ Data Labels</strong></summary>
<a id="-data-labels"></a>

Print the numeric value of every visible data point right above its bar / line / point — the same kind of inline annotation ApexCharts calls `dataLabels`. Useful when you want the chart to be readable at a glance without forcing the viewer to hover for every value.

```yaml
entities:
  - entity: sensor.solar_production_today
    graph_type: bar
    aggregate_func: change
    show_data_labels: true
    decimals: 1
    color: "#f1c40f"
```


### How it works

- Labels render above each point, in the entity's color, with a card-background halo so they stay readable over crowded areas. On a `stacked: true` bar chart each label is centered inside its own segment instead, in white or dark text — whichever stands out against that segment's color — and a segment too short to hold the number shows no label.
- Number formatting follows the entity's own `decimals` and `number_format` settings — no separate config.
- For **bars**, the font size adapts to the available bar width and shrinks down to a minimum of 7 px — it stops shrinking there and the label is still drawn, so on very narrow bars labels can overlap. Use `data_labels_font_size` to pin a specific size if you'd rather control it yourself: it is used as is, however narrow the bars are.
- For **lines / steps**, labels anchor to the X position of each data point at a default 10 px.

### When to use it

- Bar charts of daily / hourly aggregates where the exact number matters (energy, rain, hours of sunshine)
- Compact summary cards where hover isn't practical (mobile, kiosk displays)
- Reports / screenshots where the chart needs to stand alone without tooltip interaction

### When NOT to use it

- High-density line charts — labels will overlap and become illegible
- When you already use `show_extrema` to highlight just the peaks; the two combined creates visual noise

### Editor

Entity → **Graph** tab → **Data Labels** toggle, sitting next to **Show Average** and **Break on Gaps**. The toggle appears in Timeline mode only; Break on Gaps stays visible in every chart mode.

</details>

<details>
<summary><strong>✨ Sparkline Mode</strong></summary>
<a id="-sparkline-mode"></a>

Card-level `sparkline: true` strips all chrome and renders ultra-compact inline graphs. Only available in Timeline mode.

![Sparkline Example](https://raw.githubusercontent.com/cataseven/Statistics-Graph-Chart-Card/main/images/sparkline-example.png)

```yaml
sparkline: true
entities:
  - entity: sensor.temperature
    color: "#ff4757"
  - entity: sensor.humidity
    color: "#378ADD"
grid_options:
  columns: 12
  rows: 2
```

Each entity becomes one row: name + value + trend icon on the left, tiny graph on the right. Removed: header, icon, toolbar, axes, grid, tooltip, legend, annotations. Preserved: entity colors, line smoothing, fill, trend icons, live streaming, color thresholds, and rise/fall colors.

</details>

<details>
<summary><strong>🔋 Battery Icon</strong></summary>
<a id="-battery-icon"></a>

Display a battery level indicator on the card. When a header exists (title or icon), the battery appears in the top-right corner. When there's no header, it appears on the right side of the state row.

![Battery Example](https://raw.githubusercontent.com/cataseven/Statistics-Graph-Chart-Card/main/images/battery.png)

```yaml
battery_entity: sensor.temperature_battery
battery_low_threshold: 20
```

Color adapts to battery level:

| Level | Color |
|-------|-------|
| >50% | Green |
| 25–50% | Yellow |
| low–25% | Orange |
| Below threshold | Red |

The low threshold defaults to 20% and accepts a number, entity ID (`sensor.x`), or entity attribute (`sensor.x.attribute`). Hover shows the entity friendly name and exact percentage.

The icon and percentage text scale proportionally with the **Header & Battery Size** setting (`card_header_size`). This applies in both header and state row positions.

> **Editor:** Chart Settings → **Overlay** tab → *Battery*

</details>

<details>
<summary><strong>🏷️ Compact Legend</strong></summary>
<a id="-compact-legend"></a>

Card-level `show_legend: true` adds a compact color-coded entity name key below the graph. Just colored dots and names — no values, no stats. Wraps to multiple lines on narrow cards. Every enabled entity is listed, including `show_graph: false` rows — set [`show_in_compact_legend: false`](Entity-Settings#option-show_in_compact_legend) on an entity to leave it out *(v4.07)*. With [`auto_hide_from_legend: true`](General-Settings#option-auto_hide_from_legend) an entity also leaves it while its threshold hides it *(v2026.12.2)*.

```yaml
show_legend: true
entities:
  - entity: sensor.memory
    name: "Memory"
    color: "#f39c12"
    show_state: false
  - entity: sensor.disk
    name: "Disk"
    color: "#85b7eb"
    show_state: false
  - entity: sensor.cpu
    name: "CPU"
    color: "#00bcd4"
    show_state: false
```

This produces: `● Memory  ● Disk  ● CPU` in a centered wrapping row below the graph. Combine with `show_state: false` on entities to maximize graph area while still identifying colors.

For per-entity statistics (Min, Avg, Max, Sum, Last, Live), use the entity-level **Legend** toggle instead — see [Entity Legend Stats](#per-entity-legend-stats).

### Show only one entity: `legend_click_mode` *(v2026.12.1)*

By default, a click on a name hides that entity, and another click shows it again. With `legend_click_mode: 2`, a click shows **only** that entity:

```yaml
show_legend: true
legend_click_mode: 2
```

| On a name in the legend | What happens |
|---|---|
| Click | Only this entity is shown. Click another name to switch, or the same one again to bring the others back |
| Double-click | Only this entity is hidden. Double-click again to show it |
| Ctrl/Cmd+click, or press and hold | This entity is added or removed |

It also works in the [legend with numbers](#per-entity-legend-stats) and in the state row, except for entities with a `tap_action`. A single click waits a moment, in case it becomes a double-click.

> **Editor:** Chart Settings → Chart → Visual Options → *Legend Click Mode*, visible while a legend is on

![tempo](https://raw.githubusercontent.com/cataseven/Statistics-Graph-Chart-Card/main/images/temp.gif)

</details>

<details>
<summary><strong>📊 Per-Entity Legend Stats</strong></summary>
<a id="-per-entity-legend-stats"></a>
<a id="per-entity-legend-stats"></a>

Each entity's Legend toggle (`show_in_legend: true`) lets you choose which statistics to display. Select any combination of Min, Avg, Max, Sum, Last and Live.

```yaml
entities:
  - entity: sensor.temperature
    show_in_legend: true
    legend_stats:
      - avg
      - last
  - entity: sensor.humidity
    show_in_legend: true
    legend_stats:
      - min
      - max
```

`min`, `avg`, `max` and `sum` describe the **time range currently on screen**, and `last` is the final plotted value in it — so all five move when you change the period or zoom.

**`live`** *(v3.32)* is different: for a normal history-backed entity it is the **state right now**, independent of the displayed range.

```yaml
entities:
  - entity: sensor.power
    show_in_legend: true
    legend_stats:
      - avg
      - live      # today's average, next to what the meter reads this second
```

It goes through the same value pipeline as the state row, so the two agree on what the number *means*:

- an `attribute:` entity shows that attribute, not the entity's own state;
- a `state_map` entity shows its mapped text label;
- `value_factor` and `value_transform` are applied; an inverted row (`invert`) shows the positive number, like the state row;
- with `price_entity` it shows the **priced** value (the newest point of the cost chart), and `—` while that chart has no data;
- with `ref_entity` it shows the **combined** value (the `A − B` your chart draws), and shows `—` rather than a misleading number if the combination has nothing to report;
- comparison ghost rows never get a Live value — a ghost shares the main entity's ID, so "now" would be printed under a "previous period" heading.

One deliberate difference from the state row: `primary_state_as` (and the legacy `show_state_last`) are **ignored** here. Those pick what the state row displays; the Live chip is always the live reading, so a card with `primary_state_as: max` shows the max in the header and the current value in the legend.

As in the state row, four configurations have no live state and show a value of the loaded period instead: rows with `price_entity` or `ref_entity` the newest point of the calculated series, long-term-statistics rows the last point, rows with an `offset` the point nearest to now. It changes with the period, not with a zoom.

Otherwise the Live value refreshes as soon as the entity changes, without waiting for the next data refresh.

**Units** *(v4.09)* — add `unit` to the list and every value in that row carries the entity's unit:

```yaml
entities:
  - entity: sensor.living_room_temperature
    show_in_legend: true
    legend_stats: [min, avg, max, live, unit]   # MIN 14.5 °C  AVG 21.8 °C  MAX 29.4 °C  LIVE 23.6 °C
  - entity: sensor.living_room_humidity
    show_in_legend: true
    legend_stats: [min, max, unit]              # MIN 11.5 %  MAX 25.1 %
```

- It is the unit the tooltip shows: the entity's `unit` if you set one, otherwise the sensor's (or the statistic's) own unit. `unit: ""` shows none.
- A value shown as `—`, and a Live value that is text (`on`, a `state_map` label), stay without a unit.
- `legend_stats: [unit]` on its own adds the unit to the default Min, Avg and Max.
- Units make the values wider, so on a narrow card a row can take more lines; a value too wide for its column shows its unit on the line below it.

The editor shows seven checkboxes (Min, Avg, Max, Last, Sum, Live, Unit) inside the Legend section. Default is `[min, avg, max]` for backward compatibility.

**Styling** — this legend follows [`axis_style`](General-Settings#option-axis_style). The default `subtle` keeps the entity names and stat values dimmer and smaller than the rest of the card; `axis_style: native` *(v4.04)* puts both on the theme's main text colour at full strength and grows the values to 12 px, matching the axis labels. The `MIN` / `AVG` / `MAX` captions stay small and dim either way. There is no legend-only switch — `axis_style: subtle` is the way back.

</details>

<details>
<summary><strong>⬇️ State Row Position</strong></summary>
<a id="-state-row-position"></a>

Entity state rows can be placed **below** the graph instead of above. The `align_state` option accepts six positions:

| Value | Position |
|---|---|
| `left` *(default)* | Above graph, left-aligned |
| `center` | Above graph, centered |
| `right` | Above graph, right-aligned |
| `bottom-left` | Below graph, left-aligned |
| `bottom-center` | Below graph, centered |
| `bottom-right` | Below graph, right-aligned |

```yaml
entities:
  - entity: sensor.temperature
    align_state: bottom-left
  - entity: sensor.humidity
    align_state: left         # stays above the graph
```


Mix and match — some entities above, some below. Useful when you want the graph to be the first thing visible, with values underneath.

</details>
