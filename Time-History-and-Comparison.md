# Time, History and Comparison

## Jump to

- [📅 Date Picker](#-date-picker)
- [🏷️ Area names](#-area-names)
- [🏷️ Attribute names (v3.32)](#-attribute-names-v332)
- [⚡ Energy Date Sync](#-energy-date-sync)
- [📅 Show Full Period](#-show-full-period)
- [📅 Long-Range Views](#-long-range-views)
- [📆 Week Start](#-week-start)
- [↔️ Time Offset](#-time-offset)
- [👥 Period Comparison](#-period-comparison)
- [🔮 Forecast Horizon](#-forecast-horizon)

## 📚 Feature Guides


<details>
<summary><strong>📅 Date Picker</strong></summary>
<a id="-date-picker"></a>

A built-in date navigation panel that lets users browse historical data by Day, Week, Month, or Year — without leaving the dashboard.

### Setup

```yaml
type: custom:statistics-graph-chart-card
show_date_picker: true
date_picker_position: top
entities:
  - entity: sensor.temperature_living
    color: "#ff6b35"
```

### Navigation

The date picker bar shows the current period label with arrow buttons to move forward/backward:

![Date Picker Example](https://raw.githubusercontent.com/cataseven/Statistics-Graph-Chart-Card/main/images/Datepicker.gif)

- **D / W / M / Y** — switch between Day, Week, Month, and Year views
- **◀ ▶** — navigate to the previous/next period
- **Into the forecast** — *(v4.09)* on a card whose rows include a price or forecast array with dated entries (`data_attribute`) or the solar forecast (`solar_forecast`), ▶ does not stop at today: it steps to tomorrow, next week or next month for as long as the forecast reaches, and shows that period whole. Arrays shifted with `forecast_horizon` and hour / day / month profiles (`data_time_unit` other than `iso` / `epoch_*`) do not count. The card opens on the current period again after a reload. Not in the rolling `last_…` modes, and not on cards in a `date_picker_group` / `sync_group` (a group keeps all its cards on one period).
- **📅** — open the calendar popup for direct date selection
- **↺** — *(v4.03)* optional Reset button: `date_picker_reset: true` adds it to any date picker bar; it returns to `date_picker_default_mode` (or the first visible mode) and clears any custom range. A [Controller card](#controller-card--pickers-without-a-chart-v403) shows it by default (`date_picker_reset: false` hides it there)

**Layout:** the ‹ period › navigator and the D/W/M/Y + 📅 shortcuts can each sit `left` / `center` / `right`:

```yaml
date_picker_nav_position: center
date_picker_shortcuts_position: right
```

### Calendar & Presets

Click the calendar icon to open a panel with:

- **Calendar grid** — click two dates to select a custom range
- **Quick presets** — Today, Yesterday, This/Last Week, This/Last Month, This/Last Year, Last 7 Days, Last 30 Days, Last 12 Months, Last 2 / 3 / 5 Years *(new in v4.04)*

The calendar closes after your choice; click the 📅 icon to pick another range.

### Group Sync

Cards with the same `date_picker_group` share their date selection. **You don't need a visible date picker on every card** — only one card needs `show_date_picker: true`. Other cards in the same group will follow along automatically.

```yaml
# Card 1: Has the visible date picker — this is the "controller"
show_date_picker: true
date_picker_group: bedroom

# Card 2: No visible picker — just follows Card 1
date_picker_group: bedroom

# Card 3: Also follows Card 1
date_picker_group: bedroom
```

Changing the date on Card 1 updates all three cards. Cards 2 and 3 show no picker UI but their data range follows the group selection.

This is ideal for dashboards where you want one date picker controlling multiple charts without repeating the picker bar on every card.

The same mechanism exists for the other on-card controls: `interval_picker_group` for the Interval Picker, and `pph_picker_group` / `group_by_picker_group` for the on-card Points/Hour and Group By pickers — each group is independent.

*(v4.03)* One key covers all four: `sync_group: home` fills `date_picker_group`, `interval_picker_group`, `pph_picker_group` and `group_by_picker_group` that are left empty, so a set of cards needs nothing but the same `sync_group`. A picker group you set explicitly is left as it is. To drive a group without any chart at all, see [Controller card](#controller-card--pickers-without-a-chart-v403) below.

### Customizing Modes

Control which period buttons appear with `date_picker_modes`:

```yaml
# Show only Month and Year
date_picker_modes:
  - month
  - year

# Lock to Month — buttons hidden, navigation centered
date_picker_modes:
  - month
```

When only one mode is listed, the D/W/M/Y buttons are hidden entirely and the navigation (◀ label ▶) is centered for a minimal look. The 📅 calendar icon stays visible on the right.

### Scrollback (Extended Window) *(new in v3.29)*

The arrows jump period by period — for a quick *peek* into the recent past without leaving the current view, add `extended_window_multiplier`:

```yaml
show_date_picker: true
extended_window_multiplier: 2   # render 2× the period, scroll back through the extra half
```

The card renders N× the selected period but opens showing **exactly the period you picked, at its own scale and bucket density** — then you can scroll horizontally into the extra history (scrollbar or mouse wheel, per `scroll_mode`). It follows the picker: on a Week view one extra week sits behind the current one; switch to Day and it's one extra day. The picker's header and arrows stay on the selected period — scrolling is a peek, the arrows remain the navigation. Also works without the date picker (extends `hours_to_show` or `graph_start` periods the same way).


**With forecast data** (`data_attribute` entities or `forecast_horizon` data whose points reach into the future — weather, prices): the chart opens with the **current** period in view (right edge at "now"), with the forecast reachable by scrolling **right** and history by scrolling left. This also works together with `graph_start`: normally `graph_start` cuts the window at the period's end, but with the multiplier active the forecast tail is rendered and scrollable, and the viewport spans the full selected period (so the scale doesn't creep as the day progresses). `show_full_period` is the exception — it keeps its "whole period, cut at its end" contract.

### Controller card — pickers without a chart *(v4.03)*

A **Statistics Graph Chart Controller** is a one-row card that contains only the date-picker bar and drives every chart card that shares its group. Add it from the card picker (*Statistics Graph Chart Controller*), or turn any card into one with `chart_mode: controller`. It fetches no data and needs no entities.

```yaml
# the controller
type: custom:statistics-graph-chart-controller
sync_group: home
card_header: Period
date_picker_modes: [day, week, month, year, last_1h, last_6h, last_12h, last_24h, last_7d, last_30d]   # the default set
date_picker_default_mode: last_24h    # optional: open here on every load

# a chart it drives — no picker of its own, just the same group
type: custom:statistics-graph-chart-card
sync_group: home
entities:
  - entity: sensor.living_room_temperature
```

- **One bar, one active state** — calendar periods (D/W/M/Y with ◀ ▶, the calendar popup with presets and custom ranges) and rolling windows (`1H`, `6H`, `12H`, `24H`, `7D`, `30D` …) share the bar. Choose the buttons with `date_picker_modes`; `date_picker_nav_position` / `date_picker_shortcuts_position` align them.
- **Reset** — the ↺ button returns to `date_picker_default_mode` (or the first visible mode) and clears a custom range. A controller shows it by default (`date_picker_reset: false` hides it); a normal chart card gets it with `date_picker_reset: true`.
- **Rolling hours are exact** — `1H`, `6H` and `12H` count elapsed hours, so a window that crosses a daylight-saving change is still 1, 6 or 12 hours long.
- **Late joiners** — a chart card that loads after the controller asks for the current period when it connects, so it never starts out of step. The selection is remembered per group in the browser.
- **`sync_group`** fills the picker group keys that are left empty (`date_picker_group`, `pph_picker_group`, `group_by_picker_group`, and `interval_picker_group` on chart cards), so one name is enough on both sides. Chart cards in a controlled group should not show a date picker of their own — if one does, both are masters and the last click wins.
- The controller can also host the **Resolution** and **Group By** pickers (Overlay tab in the editor, or `show_pph_picker: true` / `show_group_by_picker: true`). Reset clears those overrides too.
- A controller that has no remembered selection yet (first use in a browser, or the editor preview) asks its group for the current period before it broadcasts anything, so opening the card picker never resets a live dashboard.
- Layout: the card reports one row (`rows: auto`, full width in Sections view by default); override with `grid_options`. Chart-only options are ignored.
- Cards still running an older card version ignore the `1H`/`6H`/`12H` modes when a controller selects them (they keep their own mode and follow the offset only).
- *(new in v4.04)* The multi-year windows `2Y`, `3Y` and `5Y` (`last_2y`, `last_3y`, `last_5y`) reach 24, 36 or 60 months back from the same day and time, and the arrows step a whole period — one click back from *Last 2 years* starts two more years earlier. The calendar popup lists them as **Last 2 Years** / **Last 3 Years** / **Last 5 Years** quick presets as well. Pair them with `auto_scale_points: true` so the card buckets by month instead of drawing every interval, and expect `last` / `first` / `diff` / `max` aggregates to read from daily rows beyond roughly a year.

**Editor** — the controller's editor shows the Calendar tab (Sync Group, Reset Button, Visible Modes, Default Mode, Window Step, alignment), the Overlay tab reduced to the Resolution / Group By pickers, and the Card Settings panel. On a regular card, Chart Mode → **Controller** does the same.

`sync_group` covers the pickers only — Tooltip, Zoom and Scroll Sync keep their own group keys, see [Multi-Card Sync](Multi-Card-Sync).

### Rolling windows (Last 15m … Last 5Y)

Alongside the calendar modes, the picker offers **rolling windows** that always end at *now*: `last_15m`, `last_30m`, `last_1h`, `last_6h`, `last_12h` *(v4.03)*, `last_24h`, `last_3d`, `last_7d`, `last_15d`, `last_30d`, `last_90d`, `last_180d`, `last_12m`, `last_2y`, `last_3y`, `last_5y` *(new in v4.04)*. Unlike Day / Week / Month / Year (which snap to calendar boundaries), these show the **last *N* up to the current moment**, and the ◀ ▶ arrows jump a full *N* back/forward (e.g. the previous 7 days).

Use them two ways:

```yaml
# Always open on the last 7 days
show_date_picker: true
date_picker_default_mode: last_7d
```

```yaml
# Offer rolling buttons in the picker bar (shown as 24H / 7D / 30D …)
show_date_picker: true
date_picker_modes:
  - day
  - last_7d
  - last_30d
```

- As **Default Mode** (`date_picker_default_mode`) a rolling window is forced as the starting view on every load. `last_15m` / `last_30m` work here too; on a Controller this is how the dashboard opens on the last 15 or 30 minutes.
- As **Visible Modes** (`date_picker_modes`) the rolling options appear as extra buttons — `15m`, `30m`, `1H`, `6H`, `12H`, `24H`, `3D`, `7D`, `15D`, `30D`, `90D`, `180D`, `12M`, `2Y`, `3Y`, `5Y` — next to D/W/M/Y. Calendar modes are on by default; rolling buttons are off until you add them. In the editor the two families are shown under separate **Calendar periods** / **Rolling windows** headings, and on the picker bar a thin divider separates the D/W/M/Y buttons from the rolling ones so the two aren't mistaken for each other. *(v3.30)*
- `last_15m` / `last_30m` *(v4.09)* are the way to offer minutes on a Controller card, which has no interval picker; give the charts that follow it `auto_scale_points: true` for one point per minute.
- The label reads e.g. *Last 7 days* at the current window, switching to a date range (`May 16 – May 23`) once you navigate back.
- *(v4.03)* The hour windows `1H`, `6H` and `12H` count exact elapsed hours — a window that crosses a daylight-saving change is still 1, 6 or 12 hours long — and once you step back through them the label shows the time of day. A [Controller card](#controller-card--pickers-without-a-chart-v403) offers them by default; cards still running an older card version ignore these three modes when a controller selects them (they keep their own mode and follow the offset only).

### Window Step

`date_picker_step` controls how many units make up one "window". Default `1` = the legacy behavior (each click moves one day, one week, one month, etc.). When you set it higher, the picker becomes a **rolling N-unit window** and prev/next buttons jump a full N units at a time.

```yaml
# Last 4 weeks, prev/next jumps 4 weeks
show_date_picker: true
date_picker_step: 4
date_picker_modes:
  - week
```

```yaml
# Last 30 days, prev/next jumps 30 days
date_picker_step: 30
date_picker_modes:
  - day
```

The label adapts automatically: `step > 1` shows the date range (`Mar 11 – Apr 7`), `step = 1` keeps the existing single-period labels (`April 2026`, `Apr 1 – Apr 7`).

> **Editor:** Chart Settings → **Calendar** tab → *Date Navigation* → *Window Step* (appears next to *Visible Modes* when the date picker is enabled)

### Behavior

| Period | X-axis range | Live updates |
|---|---|---|
| **Today** | 00:00 → now (→ end of day with `show_full_period: true`) | ✅ Active |
| **Yesterday** | 00:00 → 23:59 | ❌ Paused |
| **This Week** | Start of the week → now (→ end of the week with `show_full_period: true`) | ✅ Active |
| **Rolling buttons** (24H, 7D, 30D …) | 24 hours, 7 days, 30 days … ago → now | ✅ Active |
| **Two dates clicked in the calendar** | First day 00:00 → last day 23:59 | ✅ Active if the last day is today |
| **Calendar presets** (Last 7 Days … Last 5 Years) | First day 00:00 → the minute of the click | ❌ Paused |

### Editor

Chart Settings → **Calendar** tab → *Date Navigation* → **Date Picker** toggle. Position and Group options appear on the same row. The **Group** field is always editable — even when the Date Picker toggle is off — so you can assign a group to cards that don't show their own picker. When enabled, a **Visible Modes** section appears below with D/W/M/Y checkboxes plus the rolling options (1H / 6H / 12H / 24H … 12M), and a **Default Mode** dropdown that also lists the rolling windows. The **Date Nav** and **Shortcuts** dropdowns control where the navigator and the mode buttons sit in the bar. *(v4.03)* The same tab also carries the **Sync Group** field (`sync_group`) and the **Reset Button** toggle (`date_picker_reset`).

### Notes

- Cannot be used together with `energy_date_sync` — enabling one disables the other
- Date picker state is persisted in `localStorage` and restored on page reload
- The current period ends at the current time; `show_full_period: true` extends the X-axis to the end of the period
- Cards with only `date_picker_group` / `sync_group` (no `show_date_picker`) use their normal `hours_to_show` until a sync event arrives from a card in the same group — in a group driven by a [Controller card](#controller-card--pickers-without-a-chart-v403) a late-joining card asks for the current period as soon as it connects *(v4.03)*

</details>

<details>
<summary><strong>🏷️ Area names</strong></summary>
<a id="-area-names"></a>

Append each entity's **Home Assistant area** to its label. Handy when a card mixes rooms, and essential with integrations like **Advanced History** that hand several entities the *same* friendly name (three `Heating Temperature` sensors, one per room, otherwise indistinguishable):

```yaml
type: custom:statistics-graph-chart-card
include_area_names: true   # default false
entities:
  - entity: sensor.lounge_heating    # friendly_name: "Heating Temperature"  (area: Lounge)
  - entity: sensor.office_heating    # friendly_name: "Heating Temperature"  (area: Office)
  - entity: sensor.fridge            # friendly_name: "Fridge Temp"          (area: Kitchen)
  - entity: sensor.lounge_lamp       # friendly_name: "Lounge Lamp Power"    (area: Lounge)
```

Legend result:

```
Heating Temperature · Lounge
Heating Temperature · Office
Fridge Temp · Kitchen
Lounge Lamp Power              ← already says "Lounge", not doubled up
```

### Only the area name *(v4.07)*

When every sensor on the card stands for one room, the entity name is noise: what you want to read under each value is just the room. `use_only_area_name: true` replaces the label with the area alone — the value on top, *Master Bedroom* below it — in the state row, legend, tooltip, stats, exports and the pie, ranking and other summary charts:

```yaml
type: custom:statistics-graph-chart-card
use_only_area_name: true   # default false
entities:
  - entity: sensor.bedroom_multisensor_temperature   # friendly_name: "Monitorbug-Morty Multisensor Temperature"  (area: Master Bedroom)
  - entity: sensor.theatre_rack_temperature          # no area of its own — its device is in Theatre Room
  - entity: sensor.garage_temperature                # no area
```

State row result:

```
21.4 °C            24.1 °C         14.2 °C
Master Bedroom     Theatre Room    Garage Temperature   ← no area, keeps its own name
```

The rules below apply unchanged: the area comes from the entity or, failing that, its device; an explicit `name:` is never touched; a comparison ghost reads *Master Bedroom (previous period)*. The "name already contains its area" rule has nothing to do here — *Master Bedroom Humidity* simply becomes *Master Bedroom*, so two entities in the same room get the same label; give one of them a `name:` if you need to tell them apart. The area is the whole label, so the **Attribute names** options do not touch it (an entity without an area still follows them); for *Current temperature · Lounge* use `use_only_attribute_name` together with `include_area_names`. `use_only_area_name` and `include_area_names` are **alternatives**: the visual editor turns one off when you switch the other on, and in YAML `use_only_area_name` wins if you set both.

### Rules

- Every entity that has an area gets it — there is **no** duplicate detection. A rule that only fired on collisions would make your legend change shape whenever an unrelated entity was added or removed; if you switch this on, you want the areas.
- The area is taken from the entity's own area registry entry; if it has none, the card falls back to the entity's **device** area. If neither resolves, the name is left unchanged.
- A friendly name that **already contains** its area (e.g. *Lounge Heating Temperature* in the Lounge) isn't doubled up.
- An explicit `name:` (including template names) is your own label and is never modified.
- Applies to the state row, legend, tooltip, stats, exports and the editor's entity list, so every surface agrees.
- Comparison ghosts inherit the parent's label — *Heating Temperature · Lounge (previous period)*, or *Lounge (previous period)* with `use_only_area_name`.
- Off by default. Resolution is a couple of registry key-lookups per configured entity, so the cost is negligible.

### Editor

Chart Settings → **Chart** tab → *Visual Options* → the **Area names** and **Area names only** *(v4.07)* toggles (next to the legend options). Switching one on turns the other off.

</details>

<details>
<summary><strong>🏷️ Attribute names</strong> <em>(v3.32)</em></summary>
<a id="-attribute-names-v332"></a>

When a card plots **two attributes of the same entity**, both series carry that entity's friendly name — so the legend and the tooltip show the same label twice and there is no way to tell which line is which:

```yaml
entities:
  - entity: climate.lounge_heating
    attribute: current_temperature     # legend: "Lounge Heating"
  - entity: climate.lounge_heating
    attribute: temperature             # legend: "Lounge Heating"   ← identical
```

Two card-level options qualify the label with the attribute, everywhere the name appears — state row, legend, tooltip, stats and exports:

```yaml
include_attribute_name: true      # "Lounge Heating · Current temperature"
use_only_attribute_name: true     # "Current temperature"
```

| Options | Label |
|---|---|
| neither | `Lounge Heating` |
| `include_attribute_name` | `Lounge Heating · Current temperature` |
| `use_only_attribute_name` | `Current temperature` |
| `use_only_attribute_name` + `include_area_names` | `Current temperature · Lounge` |
| `use_only_area_name` *(v4.07)* | `Lounge` |
| `use_only_area_name` + either attribute option | `Lounge` — the area is the whole label |

Details:

- **Only rows that actually plot an attribute change.** An entity graphed on its own state has no attribute name, so it is left exactly as it was — which means you can turn these on for a whole card without touching its ordinary series.
- **An explicit `name:` always wins**, as everywhere else in the card.
- The attribute label comes from **Home Assistant's own translated attribute name** when your HA version provides one, so a German dashboard reads *Zieltemperatur*. Otherwise the attribute key is humanised: `current_temperature` → `Current Temperature`. The runtime attribute picker uses the same label, so the dropdown and the chart always name an attribute the same way *(v3.32)*.
- With `ref_entity`, both halves of the combined name are qualified — `Current Temperature - Target Temperature` rather than one attribute minus a bare entity name.
- Rows using `data_attribute` (an attribute *array* such as a forecast) are never renamed after `attribute:`, since that is not what they plot.
- If you switch attributes with the runtime **attribute picker**, the label follows.
- The two options are **alternatives**, not a stack. In the visual editor, switching one on turns the other off; in YAML, `use_only_attribute_name` wins if you set both.
- It cooperates with `include_area_names`: the "name already contains its area" rule is evaluated against the label you will actually see, so `Lounge Heating` keeps its area suppressed while `Current temperature` correctly gains `· Lounge`.
- With `use_only_area_name` the area **is** the label: an entity whose area resolves reads `Lounge` whatever the attribute options say, while entities without an area still follow them. For the attribute *and* the room, combine `use_only_attribute_name` with `include_area_names` — `Current temperature · Lounge` *(v4.07)*.

### Editor

Chart Settings → **Chart** tab → *Visual Options* → the **Attribute names** and **Attribute names only** toggles, next to *Area names* and *Area names only*.

</details>

<details>
<summary><strong>⚡ Energy Date Sync</strong></summary>
<a id="-energy-date-sync"></a>

Syncs the card's time range with Home Assistant's Energy dashboard date picker or the [energy-period-selector-plus](https://github.com/flixlix/energy-period-selector-plus) custom card.

![Energy Date Sync Example](https://raw.githubusercontent.com/cataseven/Statistics-Graph-Chart-Card/main/images/picker.gif)

### Setup

```yaml
type: custom:statistics-graph-chart-card
energy_date_sync: true
entities:
  - entity: sensor.energy_consumption
    color: "#ff4757"
    aggregate_func: sum
  - entity: sensor.solar_production
    color: "#2ecc71"
    aggregate_func: sum
```

Place the card on the same dashboard as an Energy date picker. When the user selects a day, week, month, or custom range, this card automatically updates to show the same period.

### Behavior

| Date selection | X-axis range | Live updates |
|---|---|---|
| **Today** | 00:00 → current time | ✅ Active — graph updates in real time |
| **Yesterday** | 00:00 → 23:59 | ❌ Paused — historical data is frozen |
| **This week** | First day of your week, 00:00 → current time | ✅ Active |
| **Last week** | First to last day of your week, 00:00 → 23:59 | ❌ Paused |
| **This month** | 1st 00:00 → current time | ✅ Active |
| **Custom range** | Start → End (clamped to now if end is in the future) | Depends on whether end is today |

### Compatible with

- HA's built-in Energy dashboard date picker (DAY / WEEK / MONTH / YEAR)
- [energy-period-selector-plus](https://github.com/flixlix/energy-period-selector-plus) custom card
- Any card that uses HA's energy data collection system

### Multiple date pickers *(new in v4.02)*

By default the card follows HA's **default** energy collection — the one the built-in Energy dashboard and a plain `energy-date-selection` card use, so every synced card on every dashboard shares one date selection. If you run several dashboards, each with its own `energy-date-selection` card carrying a `collection_key`, set `energy_collection_key` to the same key to bind this card to that specific picker:

```yaml
type: custom:statistics-graph-chart-card
energy_date_sync: true
energy_collection_key: energy_dashboard2   # matches the energy-date-selection card's collection_key
entities:
  - entity: sensor.energy_consumption
```

Each dashboard then keeps its own independent date picker. Leave `energy_collection_key` empty to follow the default energy collection. Home Assistant requires an `energy-date-selection` card's `collection_key` to start with `energy_`, so a working key always carries that prefix.

### Editor

Chart Settings → **Calendar** tab → *Date Navigation* → **Energy Date Sync** toggle, with the **Key** input inline next to it for `energy_collection_key`.

### Notes

- When `energy_date_sync` is active, it overrides `hours_to_show` and the interval picker selection
- Period changes made in the Energy dashboard are picked up instantly — no polling, no refresh delay
- If the Energy panel hasn't loaded yet, the card retries every 2 seconds for up to 60 seconds

</details>

<details>
<summary><strong>📅 Show Full Period</strong></summary>
<a id="-show-full-period"></a>

Extends the X-axis to cover a complete calendar period, leaving empty space after the current time. A dashed vertical "now" line marks where live data ends. On a chart with bars grouped by `hour`, `2h` … `24h`, `date` or `week` the now line stands at the exact time, inside the running [bar](Layout-and-Appearance#-period-bars) *(v2026.12.3)*, and a line's point for that period is drawn on the bar's centre, like every completed period *(v4.09)*. Beside a step that covers its bars and goes on past now, such as a price list, the now line walks through the running bar too, also with the default grouping *(v2026.12.2)*.

```yaml
graph_start_hour: 0
hours_to_show: 24
show_full_period: true    # X-axis: 00:00 → 23:59, empty after now
```

The end of the period is determined by `graph_start`:

| `graph_start` | X-axis extends to |
|---------------|-------------------|
| off | End of today (next midnight) |
| `week` | End of week (next first day of your week, 00:00) |
| `month` | End of month (1st of next month) |
| `year` | End of year (Jan 1st next year) |
| any value + [`graph_span`](General-Settings#option-graph_span) | End of the span *(v2026.12.3)* |

### What ends at *now* *(v4.03)*

- **States stop at *now*.** [State Timeline](Chart-Modes#state-timeline) bands, state strips (`graph_type: state_strip`) and entity-driven `span` [annotations](Zoom-Export-and-Tools#-annotations) end at *now* — the last known state is never drawn into the future. Comparison rows and forecast series, whose periods really are complete, are unaffected.
- **Complete buckets reach the right edge.** In calendar-bucketed views (day points in a week, month …) a line or area whose last bucket is complete — a previous-period comparison, or the main series of a finished period — is drawn flat to the end of that bucket so it reaches the right edge. The live series still stops at *now* (beside bars on an `hour`, `2h` … `24h`, `date` or `week` grid: on the centre of the running period's bar *(v4.09)*), and the extension is drawing only: tooltips, statistics, markers and CSV export ignore it.

### With Energy Date Sync

`show_full_period` also works with `energy_date_sync: true`. When the energy date picker selects a current period (today, this week, this month), the X-axis extends to the full period end. Past periods display in full as before.

```yaml
energy_date_sync: true
show_full_period: true    # energy picker "This Month" → X-axis: Apr 1 → May 1
```

This is especially useful for:
- **Imported data** (energy, gas) that arrives with a few days delay — the graph shows the gap instead of filling it with the last known value
- **Day comparison** with offset — today's card shows a partial day with empty space; yesterday's card (offset: 24) shows a complete day
- **Weekly/monthly dashboards** — see the full period at a glance with the "now" marker
- **Energy dashboard** — combine with `energy_date_sync` to see the full billing period
- **Solar forecast rows** ([`solar_forecast: true`](Entity-Settings#option-solar_forecast)) — a synced or date-picker window without it ends at *now* and is then stretched to the last forecast hour; with it the card stays on the selected period and the forecast is clipped to it

> **Editor:** Chart Settings → **Calendar** tab → *Time Window* → *Show Full Period* checkbox

![full Example](https://raw.githubusercontent.com/cataseven/Statistics-Graph-Chart-Card/main/images/full1.png)

</details>

<details>
<summary><strong>📅 Long-Range Views</strong></summary>
<a id="-long-range-views"></a>

Visualize data over weeks, months, and years with calendar-aware grouping and native HA statistics.


### Weekly, Monthly, and Yearly Grouping

```yaml
group_by: week
graph_start: month               # this month's weeks
entities:
  - entity: sensor.energy_total
    graph_type: bar
    aggregate_func: change       # consumption per week
```

```yaml
group_by: month
graph_start: year          # start from Jan 1
```

```yaml
group_by: year
hours_to_show: 87600             # ~10 years
entities:
  - entity: sensor.energy_total
    graph_type: bar
    aggregate_func: change       # annual consumption
```

When `group_by` is set to `date`, `week`, `month`, or `year`, the card fetches data using native HA statistics periods (`period: 'day'`, `'week'`, `'month'`). Year mode fetches monthly data and aggregates client-side. This enables Home Assistant's native `change` column for counters (a `change` series on a sensor without that column — `state_class: measurement` — reads hourly rows instead, like `diff`, `max`, `first` and `last` on such sensors *(v4.06)*) and bypasses the database retention limit — you can display a full year of data even if your recorder purge is set to 10 days.

### Rolling views up to a year *(v4.09)*

With the default grouping (`group_by: interval`), a rolling view — the interval picker's 6M and 1Y buttons, any `hours_to_show` up to 8784 (a year), and the date picker's *Last 180 days* and *Last 12 months* — reads Home Assistant's **hourly** statistics, the same rows as 90D. Only the number of points changes:

- Buckets are whole hours on round clock times in the card's time zone: 3 h at 6 months and 6 h at a year on a wide card; on narrower cards 4, 6, 8, 12 or 24 h, so the chart never has more buckets than it can draw. Each bar adds up whole hours, and a day's bars add up to that day's total.
- The line ends at *now* with the live value; moving averages and `ref_entity` rows use the same buckets.
- For one point or bar per day use `group_by: date`; for weeks or months use `group_by: week` / `month`, or `auto_scale_points: true`.
- Daily statistics are still used by calendar groupings, by views anchored to a calendar start (`graph_start`, `show_full_period`, the date picker's Day, Week, Month, Year and custom ranges), by Energy-dashboard sync and by views longer than a year.
- Wind-direction sensors keep Home Assistant's daily direction averages on these views (see *Wind direction* below).
- The first load of a year-long view reads about 8,800 rows per sensor instead of 366; later refreshes fetch only the newest hour.

### Mixing groupings in one chart *(v4.05)*

A daily series and a monthly total of the same sensor — or a daily temperature line with monthly energy bars — can share one chart. Each entity may carry its own `group_by`; the chart's time grid is the finest grouping in use, and every series grouped coarser than that grid is drawn as calendar cells on it:

```yaml
type: custom:statistics-graph-chart-card
graph_start: year
group_by: date
entities:
  - entity: sensor.heat_pump_energy
    name: Monthly
    graph_type: bar
    aggregate_func: change
    group_by: month            # monthly cells on the daily grid
    y_axis: secondary          # kWh on the right axis
  - entity: sensor.outside_temperature
    name: Temperature
    aggregate_func: avg        # daily mean, drawn on top
```

- The monthly bars span their whole calendar month (real spans on the daily axis, not equal-width slots); a window that starts mid-month gets a partial first cell, and one that ends mid-month a partial last cell. A chart that needs only one grouping gets equal-width bars from `group_by` on the card instead. List the coarse entity first so it draws behind the finer ones.
- The tooltip shows the day's values and the containing month's total; stacking never mixes different grids.
- The grid follows the finest grouping: `group_by: month` on the card with `group_by: date` on one entity gives a daily grid where the other entities become monthly cells — the same chart as `date` on the card with `month` on them. Only `raw`/`interval` cannot be set per entity, and nothing changes while the card is grouped by `raw`.
- Y axis: a monthly total is ~30× a daily value in the same unit, so give it `y_axis: secondary` (its ticks sit at the same heights as the left axis, both zeros on the shared baseline) or `independent` (private hidden scale). Editor: Entities → entity → **Data** → *Group By* (option reference: [`group_by`](Entity-Settings#option-group_by)).

### Auto-Routing to Long-Term Statistics

Even in `interval` mode with short ranges (`hours_to_show ≤ 24`), the card auto-routes to long-term statistics in three cases:

1. **Any entity declares `statistic_id` explicitly** — the user vouches that the entity has long-term statistics available. Useful for entities that exist only in the statistics database (Gazpar, Linky, etc.) or for forcing the route.
2. **`hours_to_show > 240`** (≈ 10 days, the typical recorder retention) — statistics is the only source that can serve the range, so the card switches automatically.
3. **High-frequency auto-detection** *(new in v4.02)* — when a history query for a window of at least 6 hours returns flood-size data (more than 5,000 rows *and* more than 200 rows per hour of window), the card marks that sensor high-frequency, switches it to the statistics source on the spot, and remembers the decision in the browser for a week, so the expensive query happens only once. A one-time console note reports the switch. Setting `data_source: history` on the entity opts it out.

Auto-routing operates under the default `data_source: auto` — an explicit `data_source` value, on the card or on the entity, always wins. The route is **conditional on every relevant entity having long-term statistics available** — meaning a `state_class` of `measurement`, `measurement_angle` (wind direction), `total`, or `total_increasing`, or an explicit `statistic_id`. If any entity in the card lacks LTS, the route falls back to the regular history API to keep that entity working.

When the requested range exceeds 10 days but some entities lack LTS, a console warning is printed once listing the offending entities and explaining how to enable `state_class` in HA.

**Date picker, synced picker groups and the Controller card** *(v4.04)* — a picker view of a day or less (Day, 24H, 12H, 6H, 1H, today so far, or a short custom range) that reaches no further back than about 10 days is treated like a short `hours_to_show` card and reads raw recorder history, so short spikes keep their real height. Longer views (Week, Month, 7D, 30D …), older days, cards that contain an energy counter (`total` / `total_increasing`), a `statistic_id`, a `ref_entity` or a `price_entity`, and Energy-dashboard sync keep using long-term statistics. If the recorder no longer holds the start of that day (a `purge_keep_days` shorter than 10), the card switches that sensor to statistics by itself. Set `data_source: statistics` to keep the smoother statistics view on picker days.

Statistics store 5-minute averages, which flatten bursts shorter than a few minutes. On long views, use `aggregate_func: max` when the peak matters more than the average. Statistics averages are also weighted by time: a 5-minute row holds the value averaged over the minutes it was valid, whereas a bucket built from raw history averages the readings recorded inside it, each counting once. A sensor that changes rarely (a setpoint held for 59 minutes, then changed once) shows the new reading as that hour's `avg` on raw history and the time-weighted value on statistics, so the same hour can read differently on a 24-hour and a 48-hour card. Sensors that report at a steady pace give the same number either way.

**Wind direction** (`state_class: measurement_angle`) — Home Assistant keeps a direction average that is correct across north (350° and 10° average to 0°) and no minimum or maximum. The card shows these averages unchanged when each point holds one statistics row: `group_by: hour` or `date`, or `group_by: raw`. A bucket that merges several rows (for example the default 30-minute buckets of a 7-day chart, or month cells) averages the degrees, so a northerly wind can still read S there. On rolling views longer than 90 days (6M, 1Y), such a wind-direction series keeps Home Assistant's daily direction averages, one point per day, while the other series switch to hourly rows *(v4.09)*. On these windows `max`, `min`, `delta` and the range band use the direction averages.

### Graph Start Anchoring

When `graph_start` is set, `hours_to_show` is ignored — the calendar period directly determines the start:

| Value | Behavior |
|-------|----------|
| `week` | Start from the first day of your week, 00:00 |
| `month` | Start from the 1st of the month |
| `year` | Start from January 1st, or from the day set with [`year_start_month`](General-Settings#option-year_start_month) and [`year_start_day`](General-Settings#option-year_start_day) |

[`graph_span`](General-Settings#option-graph_span) sets how long the window runs from that start, for example today and tomorrow *(v2026.12.3)*: see [Graph Span](#graph-span-today-and-tomorrow-in-one-chart-v2026123).

> **Editor:** Chart Settings → **Calendar** tab → *Time Window* → *Graph Start*

### Year starting in another month *(v4.05)*

A heating season, a school year or a fiscal year does not start on 1 January. [`year_start_month`](General-Settings#option-year_start_month) moves the start of the **Year** period:

```yaml
show_date_picker: true
date_picker_default_mode: year
year_start_month: 7              # 1 Jul → 30 Jun, header reads 2026/27
group_by: month
entities:
  - entity: sensor.gas_consumption
    aggregate_func: change
    graph_type: bar
    compare: last_year           # ghost = 1 Jul 2025 → 30 Jun 2026
```

The same key shifts `graph_start: year` (with `show_full_period` the axis then runs to 30 June). It only moves the window: the month buckets, the tick labels and the Month / Week periods stay on the calendar. Every card in a `date_picker_group`, the Controller included, should carry the same values — the group shares mode and offset, each card computes its own window. Editor: Chart Settings → **Calendar** → *Time Window* → *Year Starts On*, a calendar without a year.

The Year can also start in the middle of a month *(v2026.12.1)*: [`year_start_day`](General-Settings#option-year_start_day) sets the day, for example for a contract that runs from 14 January to 13 January.

```yaml
graph_start: year
show_full_period: true           # draws the whole year, up to the next 14 January
year_start_month: 1
year_start_day: 14               # unset or 1 = the first of the month
```

With `group_by: month`, such a chart has 13 months: 14–31 January at the start and 1–13 January at the end.

### Graph Start: Tomorrow

`graph_start: tomorrow` sets the window to tomorrow 00:00 → end of day — ideal for next-day spot prices (Nord Pool, EPEX, Tibber) via `data_attribute`. The window extends into the future automatically without `show_full_period`.

```yaml
type: custom:statistics-graph-chart-card
card_header: Tomorrow Spot Prices
graph_start: tomorrow
group_by: hour
entities:
  - entity: sensor.nord_pool_fi_contract_current_price
    data_attribute: tomorrow_hourly
    data_time_field: start
    data_value_field: value
    graph_type: bar
    decimals: 2
    unit: c/kWh
```

### Graph Span: today and tomorrow in one chart *(v2026.12.3)*

[`graph_start`](General-Settings#option-graph_start) snaps the start of the window to a calendar boundary, and [`graph_span`](General-Settings#option-graph_span) sets how long the window runs from there. Today and tomorrow, from 00:00 to 24:00, in one chart:

```yaml
type: custom:statistics-graph-chart-card
graph_start: day          # today 00:00
graph_span: 2d            # today and tomorrow
show_full_period: true    # the whole 48 h stay on the axis, also before tomorrow's prices are out
entities:
  - entity: sensor.epex_spot_data_total_price
    data_attribute: data
    graph_type: bar
```

- **Lengths:** `48h`, `2d`, `1w`, `1mo` or `1y`; `90min`, `2M` (months) and `2 days` work too. Days, weeks and months follow the calendar in the card's time zone: `2d` from today ends at 00:00 the day after tomorrow, also when the clocks change (that chart is then 47 or 49 hours long), while `48h` is always exactly 48 hours. One month from 31 January ends on 28 February. At most 10 years.
- **With `show_full_period: true`** the X axis always covers the whole span, with empty space for what has not happened or been published yet.
- **Without it** the axis ends at now and runs on as far as `data_attribute` or `solar_forecast` values reach, for example tomorrow's prices as soon as they are in the sensor, up to the end of the span; a forecast of several days stops there. With `graph_start: tomorrow` the whole span lies ahead, so the axis always covers it. A row with a positive `forecast_horizon` still extends the axis by its hours, as it does with `graph_start`.
- **Other starts:** `graph_start: tomorrow` with `graph_span: 2d` shows tomorrow and the day after, `week` with `2w` this week and the next, `month` with `3mo` this month and the next two. The span runs forward from the start; for the last full days of history use `show_full_period: true` with `hours_to_show: 48` instead.
- **In spans:** [`extended_window_multiplier`](General-Settings#option-extended_window_multiplier) scrolls back in whole spans, and `compare: previous_period` shows the span before.
- **Pickers come first:** while the date picker, [`energy_date_sync`](General-Settings#option-energy_date_sync) or the interval picker sets the window, `graph_span` is ignored, like `graph_start`. `hours_to_show` stays ignored whenever `graph_start` is set. Without `graph_start`, `graph_span` does nothing (the browser console says so).
- **Editor:** Chart Settings → **Calendar** → *Time Window* → *Graph Span*, shown once *Graph Start* is set. A value the card cannot read gets a red border. While the date picker, a sync group or Energy Date Sync sets the window, the field is greyed out and keeps its value.

### X-Axis Interval

Manual control over tick spacing:

```yaml
x_axis_interval: 2h    # Every 2 hours (00:00, 02:00, 04:00…)
x_axis_interval: 1d    # Daily (midnight)
x_axis_interval: 1w    # Weekly (Mondays)
x_axis_interval: 1M    # Monthly (1st of month)
```

Available presets in the editor: Auto, 1H–12H, 1D, 2D, 7D, 1W, 2W, 1M, 3M.

> **Editor:** Chart Settings → X Axis → *X Axis Interval*

### Grid Customization

Control the appearance of horizontal (Y) and vertical (X) grid lines independently.

```yaml
y_grid_style: solid      # dashed (default), solid, dotted, long-dash
y_grid_width: 0.5         # thickness in px (default: 1)
y_grid_color: "rgba(255,255,255,0.1)"  # any CSS color or {{ template }}
y_grid_opacity: 0.3       # 0–1 (default: 0.15)

x_grid_style: dotted
x_grid_width: 0.5
x_grid_color: "var(--divider-color)"
x_grid_opacity: 0.3
```

> **Editor:** Y Axis tab → Grid section, X Axis tab → Grid section

### Smart X-Axis Labels

The X-axis automatically adapts to the `group_by` setting:

- **Week** — Ticks on the first day of your week: "3 Mar", "10 Mar"
- **Month** — Ticks on the 1st: "Jan", "Feb" (with year when spanning multiple years)
- **Date** — Daily ticks with the weekday: "3 Tue", "4 Wed"; on charts of 30 days and more the day of the month, with the month on the first label and where a new month begins: "3 Mar", "8", "13"
- **Hour** — Hourly ticks; midnight shows date instead of "00:00"

In `interval` mode, midnight labels also show the date for any view longer than 12 hours.

On a chart with hourly, multi-hour, daily or weekly [bars](Layout-and-Appearance#-period-bars) the clock labels stay on the hour boundaries between the bars, while the day and week labels sit under the middle of their bar, like the month labels *(v2026.12.3)*.

These are the card's own labels, shown with the Date Format *Default*. A picked [`datetime_format`](General-Settings#option-datetime_format) (or [`x_axis_datetime_format`](General-Settings#option-x_axis_datetime_format)) prints its pattern on every one of these labels instead *(v2026.12.1)*, at midnight only its date *(v2026.12.2)* — see [Date Formats](Reference#-date-formats).

</details>

<details>
<summary><strong>📆 Week Start</strong></summary>
<a id="-week-start"></a>

Everything week-shaped on the card follows Home Assistant's **"First day of the week"** user setting (your profile page) — no YAML, no card option.


### What follows the setting

- **Weekly buckets** — `group_by: week` buckets start on your configured weekday
- **Date picker** — the Week view's window and the calendar popup's day grid both start on that day
- **X-axis ticks** — weekly tick marks (automatic weekly labels and `x_axis_interval: 1w`) land on that weekday; under weekly [bars](Layout-and-Appearance#-period-bars) they sit in the middle of the bar that starts on that day *(v2026.12.3)*
- **Box Plot** — weekly box buckets align to the same boundary

**Automatic** (the setting's default) derives the first day from your language, exactly like the rest of HA — Monday for most European locales, Sunday for `en-US`.

### Recorder note

Home Assistant's recorder computes weekly long-term statistics **Monday-anchored on the server** — there is no Sunday-based weekly row to fetch. When your week starts on any day other than Monday, the card transparently fetches **daily** statistics rows instead and builds the weekly buckets client-side, so totals and `change` aggregates stay correct. Nothing to configure. The same applies when the card's time zone differs from the Home Assistant server's: daily, weekly and monthly rows are stamped at the server's midnight, so the card then reads hourly statistics (for windows up to a year) and builds the day / week / month cells in the card's own zone.

</details>

<details>
<summary><strong>↔️ Time Offset</strong></summary>
<a id="-time-offset"></a>

Compare the same sensor across different time periods by adding multiple entity entries with different `offset` values. Each offset shifts that entity's data backward in time while keeping it aligned on the same graph.

```yaml
hours_to_show: 168
entities:
  - entity: sensor.energy_consumption
    name: "This week"
    offset: 0
    color: "#ff4757"
  - entity: sensor.energy_consumption
    name: "Last week"
    offset: 168
    color: "#378ADD"
  - entity: sensor.energy_consumption
    name: "2 weeks ago"
    offset: 336
    color: "#2ecc71"
```


### How It Works

- `offset: 168` means "fetch data from 168 hours (7 days) before the current display window"
- The fetched data is time-shifted forward to align with the current window on the X axis
- All rendering features work at full quality — line, bar, step, fill, gradient, points, tooltips, stacking, zoom
- Each entity with an offset gets its own API call with the correct time range

### Common offset values

| Offset | Period |
|---|---|
| `24` | Yesterday |
| `168` | Last week |
| `336` | 2 weeks ago |
| `720` | Last month (~30 days) |
| `8760` | Last year |

### Dynamic Offset via Helper Entity

Instead of a fixed number, you can point `offset` to any HA entity whose state is a number (in hours). The card reads the entity's current state and re-fetches history automatically when it changes.

```yaml
entities:
  - entity: sensor.energy_consumption
    name: "Current"
  - entity: sensor.energy_consumption
    name: "Comparison"
    offset: input_number.comparison_offset
    color: "#378ADD"
```

This works with any entity type — `input_number`, template sensors, or any sensor that outputs a numeric state. Combine with HA template sensors for fully dynamic comparisons:

```yaml
# In HA configuration.yaml
template:
  - sensor:
      - name: "Dynamic Offset"
        state: "{{ 24 if now().weekday() < 5 else 168 }}"
        unit_of_measurement: "h"
```

### Editor

Entity → **Advanced** tab → *Advanced Calculations* → **Offset** (in hours).

### Notes

- Offset entities do not receive live WebSocket updates (they show historical data)
- The state row and sparkline correctly display the last value from the offset time window — not the live entity state
- Works with all chart modes that support multiple entities
- Can be combined with `value_transform`, `value_factor`, and all other entity options
- Each offset generates a separate cache entry, so switching between views is fast

</details>

<details>
<summary><strong>👥 Period Comparison</strong></summary>
<a id="-period-comparison"></a>

Overlay a faded "ghost" of the same entity from a previous period underneath the main series — today vs yesterday, this week vs last week, this month vs last month — with a single per-entity `compare` option. Unlike a manual [Time Offset](#-time-offset) entry, `compare` needs no duplicate entity: the ghost inherits the main entity's whole configuration and stays in lock-step with it. Since v3.26, `compare` also accepts a **list** of comparisons — one ghost per entry, each reaching further back via `periods_back` — see [Multiple comparisons](#multiple-comparisons-list-form-new-in-v326) below.

### Minimal setup

```yaml
type: custom:statistics-graph-chart-card
card_header: Power — Today vs Yesterday
hours_to_show: 24
entities:
  - entity: sensor.power_consumption
    compare: yesterday
```


### Short forms

| Value | Ghost shows |
|---|---|
| `previous_period` | The window immediately before the visible one (a 24h view compares against the 24h before it; with [`graph_span`](General-Settings#option-graph_span) the span before *(v2026.12.3)*) |
| `yesterday` | Same window, one day earlier — same wall-clock time, so a daylight-saving change does not slide the ghost |
| `last_week` | Same window, one week earlier — same wall-clock time |
| `last_month` | Same window, one month earlier |
| `last_year` | Same window, one year earlier |
| *number* | Same window, that many hours earlier |
| `true` | Shorthand for `previous_period` |

### Styled example (object form)

For full styling control, use the object form — every sub-option is optional:

```yaml
type: custom:statistics-graph-chart-card
card_header: Energy — This Week vs Last Week
hours_to_show: 168
group_by: date
entities:
  - entity: sensor.energy_daily
    name: Energy
    graph_type: bar
    aggregate_func: change
    color: "#2ecc71"
    compare:
      period: last_week      # which period the ghost shows
      color: "#9b59b6"       # empty = faded main color
      opacity: 0.6           # 0.05–1
      line_style: solid      # dashed (default) | solid | dotted
      line_width: 1.5        # empty = same as main
      show_fill: true
      show_points: false
      show_in_legend: true   # empty = inherit the main entity's setting
      show_in_compact_legend: false   # empty = inherit; false leaves only the ghost out of the compact legend
      hide_on_tooltip: false          # empty = inherit; true leaves the ghost out of the tooltip
      show_delta: true       # Δ% next to the main value in the tooltip
```

| Sub-option | Default | Description |
|---|---|---|
| `period` | `previous_period` | Which period the ghost shows — same values as the short forms above (`previous_period`, `yesterday`, `last_week`, `last_month`, `last_year`, or a number of hours). |
| `label` | `null` | *(v4.09)* Your own text for the brackets of the ghost's name: `label: 2 weeks ago` reads *"Speed (2 weeks ago)"* instead of *"Speed (previous period)"*. Empty = the period's own word, which follows the card language. Shown as written in every language, and `periods_back` adds no *×2* to it. Also the *Label* field on each editor row. See [Your own label](#your-own-label-v409). |
| `layout` | `overlay` | *(new in v4.02)* How the comparison is drawn. `overlay` places the ghost on top of the current window; `sequential` extends the X-axis backward by one window and draws the previous period at its **real position**, before the live data — see [Sequential layout](#sequential-layout-new-in-v402). Sequential applies to `period: previous_period` on line/bar Timeline charts; other periods and chart modes keep the overlay drawing. |
| `periods_back` | `1` | *(new in v3.26)* How many periods back this comparison reaches — an integer ≥ 1, max `520`. `1` = the previous period, `2` = two periods ago, and so on; the value multiplies the shift of `period` (e.g. `period: last_week` + `periods_back: 2` = two weeks ago). Most useful in the [list form](#multiple-comparisons-list-form-new-in-v326) below. |
| `hide_on_load` | `false` | *(new in v3.26)* This comparison starts hidden when the card loads — click its legend entry to reveal it (the reveal sticks; it is not re-hidden). Note that clicking the **main** series in the legend still toggles the whole comparison group together. Also available as a *Hide on Load* toggle on each editor row. |
| `auto_hide_threshold` | `null` | *(v2026.12.1)* With `hide_on_load: true`: hide this comparison only while all its values match this expression, e.g. `"<10"` — see [Auto Hide Entities](Zoom-Export-and-Tools#-auto-hide-entities). |
| `color` | `null` | Ghost color. Empty = a faded version of the main entity color. The editor offers the standard color picker for this field, with `{{ }}` template support. |
| `opacity` | `0.45` | Ghost opacity, `0.05`–`1`. |
| `line_style` | `dashed` | Ghost line pattern: `dashed`, `solid`, or `dotted`. |
| `line_width` | `null` | Ghost line thickness in pixels. Empty = same as the main line. |
| `show_fill` | `false` | Draw the fill area under the ghost line. *(new in v3.27)* Also available as a *Fill* toggle on each editor row. |
| `show_average` | `false` | *(new in v3.27)* Draw a dashed horizontal line at this ghost's average value — the mean of the compared period, in the ghost color. Handy for comparing period averages at a glance. Also available as a *Show Average* toggle on each editor row. |
| `show_points` | `false` | Draw dots at the ghost's data points. |
| `show_in_legend` | `null` | Show the ghost as its own legend entry. Empty = inherit the main entity's `show_in_legend`; an explicit `false` also hides the ghost from the simple legend. |
| `show_in_compact_legend` | `null` | *(v4.07)* List the ghost in the compact legend. Empty = inherit the main entity's [`show_in_compact_legend`](Entity-Settings#option-show_in_compact_legend) (a templated main value is followed too); an explicit `false` leaves only the ghost out of the compact legend, an explicit `true` lists it even when the main entity is left out. |
| `hide_on_tooltip` | `null` | *(v2026.12.1)* Leave the ghost and its date line out of the tooltip. Empty = inherit the main entity's [`hide_on_tooltip`](Entity-Settings#option-hide_on_tooltip) (a templated main value is followed too); an explicit `true` leaves out only the ghost, an explicit `false` lists it even when the main entity is left out. With a single comparison the Δ% of `show_delta` stays next to the main value. Also available as a *Hide on Tooltip* toggle on each editor row. |
| `show_delta` | `true` | Show a Δ% next to the main value in the tooltip — green for a positive delta, red for a negative one. |

In the tooltip, each comparison row is preceded by a small line showing that ghost value's **actual date and time** (hover *15 Jul, 14:00* and the previous-period row is headed by *14 Jul, 14:00* for `yesterday`), so it is always clear which moment is being compared.

### Your own label *(v4.09)*

The brackets name the period: *(previous period)*, *(yesterday)*, *(last week)*, *(last month)*, *(last year)*. When none of them says what the chart shows — a rolling 14-day view, say, or a number of hours — give the comparison a `label`, and your words go between the brackets instead:

```yaml
type: custom:statistics-graph-chart-card
hours_to_show: 336             # a rolling 14-day view
entities:
  - entity: sensor.wind_speed
    name: Speed
    compare:
      period: previous_period
      label: 2 weeks ago       # "Speed (2 weeks ago)" instead of "Speed (previous period)"
```

- The label names the ghost wherever its name appears: legend, tooltip, State Timeline rows and the CSV export. The comparison itself, its date line in the tooltip and the Δ% do not change.
- Write it without brackets; the card adds them. Your text is shown as written, for every viewer: it is not translated, and a `{{ }}` template is shown as typed too. Leave it empty to get the period's own word, which follows the card language. In YAML, quote a label that looks like a number, a time, a date or yes/no (`label: "14:00"`), so it stays text.
- `periods_back` adds no *×2* to a label, so write the whole wording. In the [list form](#multiple-comparisons-list-form-new-in-v326) each entry takes its own label — for example `label: 2 weeks ago` on the first entry and `periods_back: 2` with `label: 4 weeks ago` on the second. Give each entry its own text; two equal labels read the same in the legend and the CSV header.
- On a stacked chart, the ghost stack's *Total* row uses the label when every comparison in that stack has the same one; otherwise it shows the period's own word.
- The label is fixed text. `previous_period` follows the window, so a date picker switching Day / Week / Month, the interval picker or a drill-down changes what is compared, but not your label. On such a card, leave the label empty (the date line above each ghost row in the tooltip always shows the compared date), or give the comparison a fixed look-back: `period: 336` (hours) or `period: last_week` with `periods_back: 2` always compares with two weeks earlier.
- In the editor it is the **Label** field of each comparison row; its placeholder shows the word the card uses when the field is empty.

### Multiple comparisons (list form) *(new in v3.26)*

`compare` also accepts a **list** of comparison objects — one ghost series per entry. Each entry takes the full sub-option set above plus `periods_back`, which sets how many periods back that ghost reaches:

```yaml
type: custom:statistics-graph-chart-card
card_header: Power — vs the last two periods
hours_to_show: 24
entities:
  - entity: sensor.power_consumption
    compare:
      - periods_back: 1        # previous period
      - periods_back: 2        # two periods ago
      - periods_back: 3
        line_style: dotted
        color: "#9b59b6"
```

- **Follows the date picker.** With the picker on Week, the entries above show the last three weeks; switch to Year and the same config shows the last three years — calendar-aligned in Month/Year modes, leap years handled.
- **Each ghost is distinct.** Later entries fade progressively by default (opacity `0.45` → `0.30` → `0.20` …), and legend entries beyond the first read *"Name (previous period ×2)"*, *"… ×3"*, and so on; an entry with its own [`label`](#your-own-label-v409) reads just that label.
- **Per-ghost tooltip.** Every ghost row is headed by its own date sub-header, and with multiple comparisons each ghost row carries its **own Δ%** against the current value. With a single comparison the tooltip looks exactly as in v3.25 — one date sub-header and the Δ% next to the main value.
- Every entry still takes the full style set (`period`, `label`, `color`, `opacity`, `line_style`, `line_width`, `show_fill`, `show_average`, `show_points`, `show_in_legend`, `show_in_compact_legend`, `hide_on_tooltip`, `show_delta`, `hide_on_load`, `auto_hide_threshold`), and hiding the main series from the legend hides all of its ghosts.
- Existing single string/object `compare` configs are untouched — the list form is purely additive.

### Sequential layout *(new in v4.02)*

By default a comparison is an **overlay** — the ghost is drawn on top of the current window, hour aligned with hour. `layout: sequential` instead draws the previous period **at its real position**: the X-axis extends backward by one window, the previous period fills the left half as a dashed line, the live data fills the right half as a solid one, and the two meet in the middle as one continuous timeline.

```yaml
type: custom:statistics-graph-chart-card
card_header: Power — last 24h in context
hours_to_show: 24
entities:
  - entity: sensor.power_consumption
    compare:
      period: previous_period
      layout: sequential
```

- The tooltip on each half shows its **real date and time** — no shifted timestamps.
- The Δ% does not apply in this layout: the two halves never share an X position.
- Brush zoom works across the whole extended axis.
- Sequential applies to `period: previous_period` on line/bar Timeline charts; other periods and chart modes keep the overlay drawing.
- In the editor, pick it from the **Layout** dropdown on the comparison row (enabled when *Compare With* is **Previous Period**).

### On State Timeline charts *(new in v4.02)*

`compare` also works in **State Timeline** mode. Each comparison renders as its **own row** directly under the main entity's row, labeled like *"Landing Motion (yesterday)"*, using the same state colors at reduced opacity. The comparison row is time-aligned with the main one — yesterday's 14:00 sits under today's 14:00 — while the tooltip on it shows the **real historical time**. Clicking the legend toggles the main row and its comparisons together. All compare forms work here — string, object, and the list form with `periods_back`; a period that reaches beyond your recorder retention simply shows an empty row.

### Behavior

- The ghost is drawn faded and dashed **under** the main series and is named *"&lt;main name&gt; (previous period)"* — the suffix follows the dashboard language. With `compare: yesterday`, `last_week`, `last_month` or `last_year` the suffix names that period instead: *"(yesterday)"*, *"(last week)"*, *"(last month)"*, *"(last year)"*. *(v4.09)* A [`label`](#your-own-label-v409) puts your own text in the brackets instead: *"Speed (2 weeks ago)"*.
- `previous_period` shifts by the current window length. In the date picker's **Month / Year** modes the shift is **calendar-aware**: July compares against June, wall-clock aligned, and month-end dates are clamped (Mar 31 → Feb 28/29). `yesterday`, `last_week` and the picker's **Day / Week** modes shift by whole days, wall-clock anchored at the window start (23 or 25 hours across a daylight-saving change); a *number* of hours stays exact.
- A main entity with its own `offset` compares against the previous period of its **shifted** window.
- *(v4.03)* In week and month views (one point per day or week) a ghost whose last bucket is complete is drawn flat to the end of that bucket, so the comparison reaches the right edge of the chart — see [Show Full Period](#-show-full-period). The extension is drawing only; tooltips, statistics and exports ignore it.
- Clicking the entity in the legend or its state row toggles the main series and its ghosts **together**.
- *(improved in v3.28)* Under `stacked: true`, ghosts stack **with each other** — the previous period appears as its own faded stacked column next to the current one (one ghost stack per comparison entry, honoring `stack_group` and the main entity's own [`stacked`](Entity-Settings#option-stacked) override *(v4.07)*). Ghosts never stack onto the current period and stay excluded from the tooltip's grand Total, so one entity with its comparison has no Total row.
- *(new in v3.28)* With stacked comparisons the tooltip also shows the **previous period's stack total**, fully translated, together with the total of the stack itself. A named stack reads *"Home Total"*, with a Δ% against the earlier period, and *"Home Total (yesterday)"*; a stack without a name reads *"Total"* and *"Total (yesterday)"*. The two rows appear as soon as one of the two stacks lists at least two values. [`tooltip_stacked_total: false`](General-Settings#option-tooltip_stacked_total) hides the stack totals; for a stack without a name, [`show_tooltip_total: false`](General-Settings#option-show_tooltip_total) hides both rows.
- Ghost values go through **exactly the same aggregation pipeline** as the main entity (`aggregate_func`, `points_per_hour`, `group_by`, transforms) — the comparison is truly like-for-like.
- Works in the **Timeline** and **State Timeline** chart modes. Ignored for `candlestick`, `fixed_value`, and `data_attribute` entities, and in sparkline mode.

### Editor

Per-entity → **Graph** tab → **Period Comparison** section (shown in Timeline and State Timeline modes; also hidden on a candlestick entity). Since v3.32 that kind of hiding is systematic: the editor drops every option that does nothing for the selected chart mode, field by field, and a section vanishes once all of its fields have gone — as does a tab once all of its sections have, moving you to the first surviving tab. Your YAML is untouched by it: a hidden option keeps its value and reappears when you switch back. Redesigned as a **list** in v3.26:

- The section starts empty with an **Add Comparison** button; each click adds one comparison row with the defaults (Previous Period, 1 period back).
- Each row holds a period select (labels now read **Previous Period** / **Day Before** / **Week Before** / **Month Before** / **Year Before** — only the labels changed, the YAML values are still `previous_period`, `yesterday`, `last_week`, `last_month`, `last_year`), a **Periods Back** input, a **Layout** dropdown (enabled only when *Compare With* is **Previous Period** — see [Sequential layout](#sequential-layout-new-in-v402)), line style, a **Label** field (your own text for the brackets; empty = the period's own word, shown as the placeholder — see [Your own label](#your-own-label-v409)), color, opacity, the **Show Δ% in tooltip** and **Hide on Tooltip** toggles, and a delete button.
- Legacy string/object `compare` configs load into the list unchanged, and a one-row list commits back to the legacy short form — your YAML stays as compact as before.

</details>

<details>
<summary><strong>🔮 Forecast Horizon</strong></summary>
<a id="-forecast-horizon"></a>

Some sensors expose a **forecast value** — their current state represents what is predicted for **N hours in the future**, not what is happening right now. Typical examples:

- `sensor.solcast_pv_forecast_leistung_in_1_stunde` — PV power expected in 1 hour
- A template sensor whose state is "temperature in 3 hours"
- A weather forecast exposed as a numeric future-hour prediction

Plotting these directly is misleading: the line shows each prediction at the time it was recorded, not at the time it is predicting. `forecast_horizon: N` fixes this by **shifting each recorded data point forward by N hours** on the X-axis so every point lands at the moment it is forecasting.

```yaml
type: custom:statistics-graph-chart-card
graph_start_hour: now
show_full_period: true
entities:
  - entity: sensor.solcast_pv_forecast_leistung_in_1_stunde
    name: "Forecast +1h"
    forecast_horizon: 1
```


The result: a line that extends **1 hour into the future** past the "now" marker, representing the forecast for each upcoming moment. The X-axis end is automatically extended by the largest `forecast_horizon` across all entities so shifted points stay visible.

### Matching the horizon to the sensor

The `forecast_horizon` value should match the actual prediction horizon the sensor represents:

| Sensor | `forecast_horizon` |
|---|---|
| `solcast_pv_forecast_leistung_in_1_stunde` | `1` |
| `solcast_pv_forecast_leistung_in_8_stunden` | `8` |
| Custom "temperature in 30 minutes" | `0.5` |

Setting a value that doesn't match the sensor's real horizon will still shift the line — but the displayed time no longer corresponds to what the sensor is actually predicting.

### Negative horizon — overlay tomorrow's forecast onto today

Some forecast integrations (Solcast PV, EPEX spot prices, weather APIs) expose **future data through entity attributes** — a single sensor whose `attributes` contain an array of timestamped points covering the next 24–48 hours. Combined with `data_attribute`, you can plot this future data directly. But what if you want to see **tomorrow's forecast on today's chart timeline** for an at-a-glance comparison?

A **negative `forecast_horizon`** shifts each point *backward* in time. Setting `-24` moves tomorrow's points 24 hours earlier so they appear at today's clock positions:

```yaml
type: custom:statistics-graph-chart-card
show_legend: true
entities:
  - entity: sensor.solcast_pv_forecast_tomorrow
    data_attribute: detailedHourly
    data_time_field: period_start
    data_value_field: pv_estimate
    name: "Tomorrow's forecast (shown today)"
    forecast_horizon: -24
```

The X-axis stays anchored to today — only the data slides into view. Combine with the live PV sensor (no horizon) on the same chart to see today's reality next to tomorrow's prediction, both aligned to the same hours.

### Combining with `offset`

`forecast_horizon` and `offset` are **orthogonal**:

- `offset` shifts the fetch window **backward** (for past-period overlay comparison)
- `forecast_horizon` shifts the display **forward** (positive) **or backward** (negative)

Both can be used on the same entity. Example: overlay yesterday's 1-hour forecast sensor onto today's timeline, shifted 1h forward:

```yaml
entities:
  - entity: sensor.solcast_pv_forecast_leistung_in_1_stunde
    offset: 24            # fetch yesterday's recordings
    forecast_horizon: 1   # show them shifted 1h forward
    name: "Yesterday's +1h forecast"
```

### Editor

Entity → **Advanced** tab → *Forecast Horizon* (in hours, supports decimals — including negative values).

### Notes

- Leave empty (or `0`) to disable — the sensor plots at its recording time as before
- The fetch window is extended backward by the largest horizon so past recordings can be retrieved and shifted forward into the visible future range
- Works with live state updates — new recordings appear on the chart at recording time + horizon
- Multiple entities can use different horizons — the X-axis is extended to cover the largest one

</details>
