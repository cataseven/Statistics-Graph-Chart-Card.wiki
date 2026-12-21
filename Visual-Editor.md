# Visual Editor

> **Navigate:** [Configuration overview](Configuration) · [General Settings](General-Settings) · [Entity Settings](Entity-Settings) · [Option Index](Option-Index)

## 🛠️ Visual Editor


The card ships with a full visual editor — no YAML required. Every option in this documentation is reachable from the Lovelace UI. Changes apply immediately without a page reload.

Since **v3.34** the editor is organized into three top-level panels, with a **search box** above them:

| Panel | What lives there |
|-------|------------------|
| **Chart Settings** | Everything about the chart itself — Chart Mode plus five tabs (Chart, X Axis, Y Axis, Overlay, Calendar) |
| **Card Settings** | Everything about the card around the chart — Header & Icon, Card Styling, Localization |
| **Entities** | One expandable card per series, each with six tabs — the whole panel disappears when Chart Mode is **Controller** *(v4.03)* |

![Editor overview](wiki-images/editor-overview.png)

Each tab button shows a small **badge with the number of options you have changed** in it, so you can see at a glance where your configuration lives.

### 🔍 Search

The search box at the top filters every setting live — type `opacity` or `border` and only the matching fields stay visible, with their panels and sections opened for you. Matching covers field labels **and** the ⓘ tooltip texts, so describing what you want (`decimals`, `stack`, `blur`…) usually finds it.

Entity settings are included: entity cards with a match open up showing just the hits, and typing an entity's **name** (as shown in its header) reveals that entity's full settings. Options that don't apply to the current chart mode never appear in results, and clearing the search puts every panel, tab and entity card back exactly the way it was.

### Chart Settings — Five Tabs

**Chart Mode** sits pinned at the top of the panel — always visible, no matter which tab you're on. Besides the chart modes, the dropdown offers **Controller** *(v4.03)*: a chart-less card that carries only the date-picker bar and drives the cards sharing its Sync Group — see [Dynamic Editor Behavior](#-dynamic-editor-behavior) for what the editor keeps in that mode. Below it, five tabs:

![Chart Settings panel](wiki-images/general-settings.png)

| Tab | Contents |
|-----|----------|
| [**Chart**](General-Settings#chart) | Graph data (hours to show, points/hour, group by, update interval, visible window, scroll mode) and the visual options (grid, animate, stacked, sparkline, auto scale + custom scale rules, compact legend, legend click mode *(v2026.12.1)*, auto hide with a threshold *(v2026.12.1)* and Remove from Legend *(v2026.12.2)*, export button…) |
| [**X Axis**](General-Settings#x-axis) | Labels (date format, bar spacing, **Corner Radius** *(v4.03)*, font size, opacity, X axis interval), visibility and grid style |
| [**Y Axis**](General-Settings#y-axis) | Labels (custom axis text, ticks, decimals, font), visibility (Y and Y2, logarithmic), grid style and bounds (min range, lower/upper bounds) |
| [**Overlay**](General-Settings#overlay) | On-card overlays: interval picker, attribute list, tooltip / zoom / scroll sync, **Zoom Buttons** *(v4.04)*, battery icon, tooltip settings (including **Crosshair Pins** *(v4.03)*) and annotations |
| [**Calendar**](General-Settings#calendar) | Date navigation (the built-in date picker: modes, position, group, presets), a **Picker Sync** section *(v4.03)* with Sync Group and Reset Button, the time window (graph start, show full period, graph span *(v2026.12.3)*) and Energy Date Picker Sync with its Key input (`energy_collection_key`, v4.02) |

Where the fields added in v4.03 sit:

- **X Axis → Corner Radius** — the bar corner radius in pixels (`bar_corner_radius`), below Bar Spacing. Leave it empty for the automatic radius (up to 5 px, never more than half the bar's width or height), set `0` for square corners. In a stacked chart only the outer end of each stack is rounded. Timeline mode only.
- **Overlay → Tooltip → Crosshair Pins** — the `crosshair` toggle, followed by **Pins** (`crosshair_pins`: `1` or `2`), **Pin Delta** (`crosshair_delta`) and **Pins in Legend** (`crosshair_legend`). What the pins do is described in [Crosshair Pins](Zoom-Export-and-Tools#-crosshair-pins).
- **Overlay → Annotations** — an entity-driven `event` or `span` row shows **Entity**, **Attribute** and **State** side by side. Leave Attribute empty to match the entity's state; fill it (e.g. `percentage`, dots reach nested attributes) and State holds the attribute value to match. A *Time span* also has the **Fill Under** list *(v2026.12.3)* beside *Source*: *Full height*, or an entity of the card: the span then fills only the area under its line, or part of its bars. If the same entity is on the card twice, give the second row a name to see it in the list; rows with an attribute are listed anyway. See [Annotations](Zoom-Export-and-Tools#-annotations).
- **Calendar → Picker Sync** — **Sync Group** (`sync_group`, one name that fills every picker group key left empty: `date_picker_group`, `interval_picker_group`, `pph_picker_group`, `group_by_picker_group`) and **Reset Button** (`date_picker_reset`, the ↺ button that returns to the Default Mode or the first visible mode and clears any custom range). See [Picker Group Sync](Multi-Card-Sync#-picker-group-sync) and the [Date Picker](Time-History-and-Comparison#-date-picker).
- **Calendar → Visible Modes / Default Mode** — the rolling-window chips under *Rolling windows* start at **15m** and **30m** (`last_15m`, `last_30m`) *(new in v4.09)*, then **1H**, **6H** and **12H** (`last_1h`, `last_6h`, `last_12h`) ahead of 24H … 12M and end with **2Y**, **3Y** and **5Y** (`last_2y`, `last_3y`, `last_5y`) *(new in v4.04)*, and the Default Mode dropdown lists the same rolling windows next to Day / Week / Month / Year.

### Card Settings — Three Tabs

The card around the chart is configured in its own top-level panel:

| Tab | Contents |
|-----|----------|
| [**Header & Icon**](General-Settings#card) | Header (title, size, alignment, color) and icon (MDI or image, position, size) |
| [**Card Styling**](General-Settings#card) | Axis Style preset (Subtle / Native, *v4.03*), height, background, border, radius, padding, shadow, background image + blur, Custom CSS *(v4.05)* |
| [**Localization**](General-Settings#card) | Card language and time zone |

In YAML nothing moved — every option keeps its name; only the editor's layout changed in v3.34.

Tabs that don't apply to the current chart mode are hidden entirely (see [Dynamic Editor Behavior](#-dynamic-editor-behavior)), and settings that depend on a toggle are automatically dimmed while the parent is off — for example, Tooltip Sync's own Sync Group field is disabled when Tooltip Sync is off.

### Entity Configuration — Six Tabs

![Entities panel](wiki-images/entity-settings.png)

Each entity panel has six tabs in a 3×2 grid:

| Tab | Contents |
|-----|----------|
| [**General**](Entity-Settings#general) | Enabled toggle and Enabled Follows field *(v4.05)*, entity picker, statistic ID, custom name, custom unit, tooltip name and tap action |
| [**Basic**](Entity-Settings#basic) | Data settings: Y axis, aggregation (plus Damp midnight reset artifacts / Ignore transient zeros), attribute, decimals, points/hour, number format — and the Legend block: Show in Legend with Min / Avg / Max / Last / Sum / Live / Unit |
| [**Graph**](Entity-Settings#graph) | Graph type (line / step / bar / candlestick / state strip *(v4.03)*), hide on load with a threshold *(v2026.12.1)*, hide on tooltip *(v2026.12.1)*, show in compact legend *(v4.07)*, stacked override (Inherit / On / Off) *(v4.07)*, graph group — chart pages *(v4.08)*, extrema, average line, moving averages, range band, period comparison, break on gaps, line / fill / data points, Y axis range |
| [**State Row**](Entity-Settings#state-row) | State visibility and layout, primary state, trend icon, timestamp and name/state positioning |
| [**Colors**](Entity-Settings#colors) | Base colors (line/fill, point, icon, state), rise/fall colors and color thresholds with direction, transition and relative (%) values |
| [**Advanced**](Entity-Settings#advanced) | Advanced calculations (time offset, value transform, value factor, cost view, forecast horizon), state map (+ *Share State* in State Timeline mode *(v4.08)*), solar forecast (Energy dashboard) and attribute data source |

Entity options also adapt dynamically based on Chart Mode — see [Dynamic Editor Behavior](#-dynamic-editor-behavior).

### Drag and Drop

Entities can be reordered by dragging the grip handle (⠿) on the left side of each entity row. The order determines drawing order on the graph and row order in the state display.

### Info Tooltips

Every configuration field has an info tooltip (ⓘ) with a detailed explanation. Hover or tap the icon next to any label to learn what the option does, see practical examples, and understand how it interacts with other settings.

---


### 🔄 Dynamic Editor Behavior

The visual editor adapts in real time based on the current configuration. Options that don't apply to the current chart mode are hidden — down to the individual toggle, not just whole tabs. A heading disappears once every field under it is hidden, and a tab disappears once all of its headings are; a single surviving field keeps its tab. If the tab you are on disappears after a chart-mode change, the editor moves you to another tab that is still available.

**Hiding never changes your configuration** *(v3.32)*. Anything you set in YAML for a hidden option is kept and reappears as soon as you switch back to a chart mode that uses it.

The rule for hiding is deliberately conservative: an option is hidden only where it provably has no effect. Anything that reaches the shared data pipeline, the legend, the state row or the tooltip counts as in use and stays visible everywhere — which is why `break_on_null`, `points_per_hour`, `invert` and the colour thresholds show in every mode even though they are not all "drawing" options.

#### Chart Mode → Chart Settings

Changing the Chart Mode dropdown instantly reconfigures the entire editor. Chart Settings has five tabs (**Chart**, **X Axis**, **Y Axis**, **Overlay**, **Calendar**) — irrelevant tabs disappear entirely based on the chart mode. The **Card Settings** panel is mode-independent and stays as it is (except in sparkline mode, below). **Controller** *(v4.03)* goes furthest: it drops the chart tabs and the Entities panel altogether, leaving only the picker settings.

| When Chart Mode is… | Visible tabs | What's hidden inside |
|---|---|---|
| **Timeline** | All five tabs | Nothing — full editor |
| **Scatter** | Chart, X Axis, Y Axis, Overlay, Calendar | Stacked / Sparkline / Animate / Auto Scale (+ Custom Scale Rules) / Visible Window + Scroll Mode / Extended Window hidden in Chart. In X Axis the label options stay (X Label Size / Opacity / Color) — what goes is X Ticks, Date Label Color, X Axis Interval, Bar Spacing, Corner Radius and the whole Grid block; in Y Axis the bounds, the Y2-Axis and Y Ticks toggles, Round Ticks, the grid block, Y Axis Format (number format) and Logarithmic go — the label, tick-count, decimals and tick-format options stay. |
| **Pie / Ranking / Polar Area / Radial Bar / Radar** | Chart, Overlay, Calendar | X Axis and Y Axis tabs gone. Chart keeps only the mode-relevant blocks (Pie block for pie, Ranking's Min / Max Value and Sort By, …). Overlay keeps the interval picker, attribute list, points/hour picker, group-by picker, tooltip and battery blocks. |
| **Gauge / Box Plot / Waterfall / Histogram** | Chart, Overlay, Calendar | X Axis and Y Axis tabs gone — these modes read no axis settings at all. Gauge adds its own block in Chart; Histogram its Bins; Waterfall its Total. |
| **Heatmap / Calendar** | All five tabs | The Y Axis tab keeps only the label and format options — bounds, ticks, grid, number format and Logarithmic go. |
| **State Timeline** | Chart, X Axis, Overlay, Calendar | Y Axis tab gone (no Y values). The X Axis tab shows label options only — size, opacity, color, and date color. |
| **Controller** *(v4.03)* | Overlay, Calendar | Chart, X Axis and Y Axis are gone, and so is the **Entities** panel — a controller draws no chart and needs no entities. Calendar keeps the picker settings (Sync Group, Reset Button, Visible Modes, Default Mode, Window Step and the alignment dropdowns); Overlay is reduced to the Resolution / Group By pickers; the Card Settings panel stays. The same editor appears for the *Statistics Graph Chart Controller* card from the card picker. |
| **Sparkline mode** | Chart | Everything else gone — sparkline is chrome-free. In **Card Settings**, the Header & Icon tab is hidden — Card Styling and Localization remain. |

#### Chart Mode → Entity Settings

Each entity's expanded settings are organized into six tabs in a 3×2 grid: **General**, **Graph**, **Basic**, **State Row**, **Colors**, **Advanced**. Switching the chart mode reshapes the visible options.

Below is the complete list of entity options that are mode-restricted. **Anything not in this table is visible in every chart mode** — including Aggregate Function, Attribute, Points/Hour, Decimals, Number Format, Break on Gaps, Y Axis (Primary/Secondary), Invert, Value Factor, Value Transform, Fixed Value, State Map, Offset, Forecast Horizon, Colour Thresholds, the rest of the State Row block and the whole Legend block.

| Option | Tab | Visible in… |
|---|---|---|
| Graph Type, Line Width, Show Line, Line Style, Bezier (Smooth), Data Points, Point Size, Show Extrema (+ min/max, timestamp, colour, font size, background), Range Band, Show Average, Moving Averages, Data Labels, Z-Index, Rise/Fall Colors | Graph / Colors | Timeline |
| Period Comparison | Graph | Timeline, State Timeline |
| Stacked (Inherit / On / Off) *(v4.07)* | Graph | Timeline |
| Stack Group | Graph | Timeline, and only while the entity is stacked — the card's **Stacked** toggle on, or the entity's **Stacked** dropdown set to *On* |
| Show Fill | Colors | Timeline, Radar |
| Point Color | Colors | Timeline, Scatter, Radar |
| Gradient | Colors | Timeline, Ranking, Radar, Gauge |
| Y Axis Range (Lower / Upper Bound) | Graph | Timeline, Scatter, Radial Bar, Radar, Heatmap, Calendar, Gauge |
| Tooltip Name | General | Timeline, Pie, Ranking, Radial Bar, Polar Area, Radar, Gauge |
| Needle Color | Colors | Gauge |
| Share State *(v4.08)* | Advanced | State Timeline |
| Trend Icon (+ period, size, up/down/stable colours) | State Row | All modes **except** State Timeline |

> Three corrections landed here in 3.32. **Invert (Mirror)** was documented as Timeline-only; it has always worked in every mode and is now shown in every mode. **Colour Thresholds** used to be hidden in Pie, Box Plot, Waterfall, Histogram and State Timeline even though they colour the legend, the state row and the tooltip there — they are now shown everywhere. **Y Axis** (Primary/Secondary) also stays visible everywhere: besides choosing an axis it selects which of `y_axis_format` / `y2_axis_format` formats that entity's numbers, and that applies in every chart mode.


#### Sparkline → Entire Card

When `sparkline` is enabled (Timeline mode only):

- **Card Settings**: the Header & Icon tab disappears; Card Styling and Localization remain
- **X Axis / Y Axis tabs**: Hidden entirely
- **Overlay tab**: Hidden entirely — overlays don't render in sparkline mode
- **Calendar tab**: Hidden entirely
- The card renders with zero chrome — no toolbar, axes, grid, or legend

#### Entity-Level Cascading

Within each entity, toggle states cascade downward — disabling a parent hides or disables all its children:

| When this is… | These become hidden / disabled |
|---|---|
| `show_graph: off` | The Graph block is marked locked (dashed border, 65% opacity) and its contents — Stack Group, Graph Group *(v4.08)*, Show Average, Break on Gaps, Data Labels — are dimmed and disabled. Graph Type, Z-Index, Extrema, Line, Range Band, Data Points and Fill are separate blocks with their own master switches and are not affected |
| `show_line: off` | Line Width, Bezier, Line Style — disabled |
| `show_fill: off` | Gradient — disabled |
| `show_state: off` | Show Last, Adaptive Color, Icon, Align, all Size fields — disabled |
| `show_trend_icon: off` | Trend Period, Trend Icon Size — disabled |

#### Entity Count Limits

The "Add Entity" button automatically hides when the chart mode's limit is reached:

| Chart Mode | Max Entities | Notes |
|---|---|---|
| Timeline | Unlimited | Mix line, step, bar freely |
| Scatter | Unlimited (at least 2) | The first is **X**, the others **Y** with one common unit *(v2026.12.4)* |
| Pie / Ranking | Unlimited | Each entity = one slice / bar |
| Radial Bar | Unlimited | Each entity = one concentric ring |
| Polar Area | Unlimited | Each entity = one equal-angle slice |
| Radar | 3+ minimum | Each entity = one spoke of the polygon |
| Heatmap / Calendar | 1 | Only the first entity is used |
| Controller *(v4.03)* | None | The Entities panel is hidden entirely — a controller fetches no data and needs no entities |

#### Option Interactions

Some options depend on or conflict with each other:

| If you set… | Then… |
|---|---|
| `value_transform` set | Runs after `value_factor`. Available variables: `x`, `first`, `last`, `min`, `max`, `avg`, `index`, plus `t`, `now`, `hour`, `weekday` *(v4.04)*. Returning `null` leaves a visible gap. State row shows the transformed value |
| `offset` set (per entity) | Data is fetched from a shifted time window but displayed aligned with the current window. Same entity with different offsets = period comparison at full graph quality |
| `stacked: true` | Only affects entities with the same `y_axis` and `graph_type`. An entity with its own [`stacked: false`](Entity-Settings#option-stacked) stays out of every stack, and `stacked: true` on an entity stacks it even while the card toggle is off *(v4.07)* |
| `auto_scale_points: true` | Only scales entities that inherit the card-level `points_per_hour` — entity-level overrides are not affected |
| `auto_scale_rules` set | Only consulted when `auto_scale_points: true`. The smallest matching `up_to_hours` threshold wins; periods beyond every threshold use the built-in auto-scale table |
| `color_thresholds` enabled | Cannot combine with `rise_fall_colors` on the same entity |
| `chart_mode: gauge` | Each dial runs from the entity's `lower_bound` to its `upper_bound` (default `0`–`100`) |
| `chart_mode: heatmap` + `color_thresholds` | Heatmap cells use threshold colors instead of single-color opacity gradient |
| `sparkline: true` | Only works in Timeline mode; ignored in other chart modes |
| `max_visible_interval` set | Enables scroll; `scroll_mode` controls whether scrollbar is visible or mouse-wheel only |
| `show_y_axis: false` | Hides primary (left) axis labels; secondary axis is not affected |
| `show_y2_axis: false` | Hides secondary (right) axis labels; primary axis is not affected. Right padding shrinks. |
| `show_legend: true` | Compact Legend appears below graph. Combine with `show_state: false` on entities for maximum graph space |
| `legend_stats` | Only takes effect when entity `show_in_legend` is `true`. Any combination of `min`, `avg`, `max`, `last`, `sum`, `live`; `unit` adds the unit after the values *(v4.09)* |
| `align_state: bottom-*` | State row renders below the graph instead of above. Can be mixed — some entities top, some bottom |
| `show_range_band: true` | Only visible in Timeline mode with line/step entities. Band is drawn behind the normal line and fill. Tooltip adds a min → max row |
| `chart_mode: radialbar` | Uses `lower_bound` / `upper_bound` per entity (default `0` to `100`) to define the 0–100% ring fill. |
| `chart_mode: radar` | Requires at least 3 entities. Uses `lower_bound` / `upper_bound` per entity for normalization |
| `energy_date_sync: true` | Card time range follows the Energy dashboard date picker. When viewing today, X axis ends at the current time and live updates continue. When viewing a past date, live updates are paused. Overrides `hours_to_show` while active |
| `statistic_id` set (with empty `entity`) | Data is fetched from the statistics database only — no History API call. State row shows last statistics value. WebSocket live updates are skipped for this entity |
| [`solar_forecast: true`](Entity-Settings#option-solar_forecast) (per entity) *(v4.07)* | The row draws the Energy dashboard's solar forecast and `entity` may stay empty: the Entity picker is marked *optional*, the row header shows a *Forecast* badge, Aggregation shows *Sum* and the Unit field hints *kWh*, and the *Forecast Source* dropdown lists the dashboard's solar sources that have a forecast once they are loaded (one disabled entry when the Energy dashboard is not configured). Switching the toggle off removes both options from the YAML |
| `color: "{{ ... }}"` | Template is evaluated by Home Assistant itself and the card updates instantly whenever the result changes — no polling. Editor color picker dims automatically. Falls back to the raw template string if resolution fails |
| `graph_start: tomorrow` | Window is tomorrow 00:00 → end of day. `show_full_period` is not required. History fetch is skipped (no past data in tomorrow's range). Ideal with `data_attribute` for forecast/spot price data |
| `y_grid_style` / `x_grid_style` | Only effective when `show_grid: true`. Applies inline SVG styles that override the default CSS class |
| `decimals` on pie/radial entity | Controls both value precision *and* percentage precision in slice labels, tooltips, and center totals |
| `compare` set (per entity) | A faded, dashed ghost of the previous period is drawn under the main series and follows the exact same aggregation pipeline — a **list** of comparisons draws one ghost per entry, each reaching further back via `periods_back`. Works in Timeline and State Timeline modes: in State Timeline each comparison renders as its own labelled row directly under the main entity's row. Legend / state-row clicks toggle main + ghosts together. The `layout` sub-option — the **Layout** dropdown on each comparison row in the editor (Overlay \| Sequential, enabled when Compare With is Previous Period) — switches a previous-period comparison on Timeline line/bar charts to sequential drawing: the X axis extends one window back and the previous period is drawn at its real position on the left. Ignored for `candlestick`, `fixed_value`, and `data_attribute` entities and in sparkline mode |
| `show_legend: "{{ ... }}"` (or any templatable toggle) | Template is resolved server-side like color templates and updates live; the default applies until the first result arrives. The editor locks the checkbox — dimmed, with a `{…}` badge and a tooltip showing the template — and never overwrites it |
| `aggregate_func: max` (per entity) | A **Damp midnight reset artifacts** checkbox appears under the Aggregation dropdown in the editor — the UI switch for `damp_reset_boundary`, shown only while the aggregate is `max` |
| `aggregate_func: change` (per entity) | An **Ignore transient zeros** checkbox appears under the Aggregation dropdown — the UI switch for `change_ignore_zero`, shown only while the aggregate is `change` |
| `chart_mode: controller` *(v4.03)* | The card becomes a chart-less picker bar that drives every card sharing its `sync_group` — the same thing as the *Statistics Graph Chart Controller* card from the card picker. The editor shows the Calendar tab, the Overlay tab reduced to the Resolution / Group By pickers and Card Settings; chart-only options are ignored. See [Controller card](Time-History-and-Comparison#controller-card--pickers-without-a-chart-v403) |
| `graph_type: state_strip` (per entity) *(v4.03)* | The entity is drawn as a band of coloured states under the X axis instead of a curve — Timeline mode only, where the Graph Type dropdown offers **State Strip**. Strips take no part in the Y axis, totals, stacking or auto-scaling; a `state_map` with `color:` entries picks the band colours, and the card-level `state_strip_height` / `state_strip_labels` tune the rows. See [Entity Settings](Entity-Settings#graph) Since v4.05 the Chart tab's Visual Options group shows *Strip Height*, *Strip Titles*, *Title Size* and *Show State Labels* for strips whenever such an entity exists. |
| `crosshair: true` *(v4.03)* | A tap or click pins the crosshair and the tooltip stays on screen; `crosshair_pins`, `crosshair_delta` and `crosshair_legend` build on it (Overlay tab → Tooltip: **Pins**, **Pin Delta**, **Pins in Legend**). While it is on, a tap places a pin, so `drill_down` does not fire on a single tap. See [Crosshair Pins](Zoom-Export-and-Tools#-crosshair-pins) |
| `sync_group` set *(v4.03)* | Fills `date_picker_group`, `interval_picker_group`, `pph_picker_group` and `group_by_picker_group` wherever they are left empty — a group key you set explicitly keeps its own value. Calendar tab → Picker Sync → **Sync Group** |
| `date_picker_reset: true` *(v4.03)* | Adds a ↺ button to the date picker bar that returns to `date_picker_default_mode` (or the first visible mode) and clears any custom range. A controller shows the button by default and `false` hides it there. Calendar tab → Picker Sync → **Reset Button** |
| `attribute` on an `event` / `span` annotation *(v4.03)* | The annotation matches that attribute's value instead of the entity's state — `state` then holds the value to match (numbers compare numerically, dots reach nested attributes). The editor's annotation row shows Entity, Attribute and State side by side. See [Annotations](Zoom-Export-and-Tools#-annotations) |
| `under` on a `span` annotation *(v2026.12.3)* | The span fills only the area under the line of the entity named in `under`, or part of its bars, instead of the full height of the chart. While that entity is not drawn (hidden in the legend, `show_graph: false` …), the span is not drawn either. In the editor it is the **Fill Under** list of a *Time span*. See [Area under a line](Zoom-Export-and-Tools#area-under-a-line) |
| `fill_from` on a `span` annotation *(v2026.12.4)* | The color starts at the lower edge of the chart (`bottom`) or at the zero line (`zero`). In the editor it is the **Fill From** list beside **Fill Under**. See [Where the color starts](Zoom-Export-and-Tools#where-the-color-starts) |

---

## Related pages

- [Configuration overview](Configuration)
- [General Settings](General-Settings)
- [Entity Settings](Entity-Settings)
- [Option Index](Option-Index)
- [↑ Back to top](#visual-editor)
