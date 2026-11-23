# Multi-Card Sync

> **Several charts in one card instead?** Per-entity [`graph_group`](Entity-Settings#option-graph_group) *(v4.08)* draws groups of entities on pages of a single card, switched with the ‹ › arrows and dots in a strip under the graph. The pages share the card's pickers, zoom and sync settings, so a paged card takes part in a sync group like any other. See [Chart pages](Layout-and-Appearance#-chart-pages).

<details>
<summary><strong>🔗 Tooltip Sync</strong></summary>
<a id="-tooltip-sync"></a>

Synchronize hover crosshairs across multiple cards on the same dashboard page. When you hover over one card, all synced cards show their tooltip and crosshair at the **same timestamp** — even if they display different entities or different time ranges.

This is a **card-level** feature (not entity-level), because what's shared is a timestamp, not an entity value. All entities on a synced card show their values at that moment simultaneously.

![Sync Example](https://raw.githubusercontent.com/cataseven/Statistics-Graph-Chart-Card/main/images/sync.gif)

### Setup

Enable Tooltip Sync on each card you want to participate, and give related cards the same Sync Group name:

```yaml
# Card 1 — Bedroom Temperature
type: custom:statistics-graph-chart-card
tooltip_sync: true
tooltip_sync_group: "bedroom"
entities:
  - entity: sensor.bedroom_temperature

# Card 2 — Bedroom Humidity (syncs with Card 1)
type: custom:statistics-graph-chart-card
tooltip_sync: true
tooltip_sync_group: "bedroom"
entities:
  - entity: sensor.bedroom_humidity

# Card 3 — Kitchen Temperature (independent)
type: custom:statistics-graph-chart-card
tooltip_sync: true
tooltip_sync_group: "kitchen"
entities:
  - entity: sensor.kitchen_temperature

# Card 4 — Energy (no sync at all)
type: custom:statistics-graph-chart-card
entities:
  - entity: sensor.energy
```

In this setup:
- Cards 1 and 2 sync with each other (both in "bedroom" group)
- Card 3 syncs only with other "kitchen" cards
- Card 4 has no sync — hovering over it broadcasts nothing, and it ignores broadcasts from others

### Sync Group Rules

| Sync Group value | Behavior |
|---|---|
| `"bedroom"` | Syncs only with other cards that have `tooltip_sync_group: "bedroom"` |
| `"kitchen"` | Syncs only with "kitchen" cards |
| *(empty / not set)* | Syncs with other **ungrouped** tooltip-synced cards only — an empty group never matches a named one |
| `tooltip_sync: false` | Card does not participate in sync at all |

> **Tip:** The group name is completely arbitrary — use room names, floor numbers, or any string you like. It just needs to match across the cards you want to link.

### How It Works

1. You hover over Card A — the card shares the hovered moment (the timestamp) with the rest of the page
2. Every other card with Tooltip Sync enabled listens for it
3. If the group matches exactly, the receiving card moves its own crosshair and tooltip to that same moment. An empty group is a group in its own right: ungrouped cards sync only with other ungrouped cards, and never with a named group
4. When you move the mouse away, all synced tooltips clear together
5. A pinned crosshair (`crosshair: true`, see [Crosshair Pins](Zoom-Export-and-Tools#-crosshair-pins)) broadcasts its time too, so the synced cards keep showing that moment until the pin is cleared — and a card holding its own pins ignores incoming hover updates *(v4.03)*

Cards with different `hours_to_show` ranges still sync correctly — the shared language is the **timestamp**, not the pixel position. A card showing 24H and a card showing 7D will both jump to 2:35 PM if that's where your mouse is.

Timeline mode only.

</details>

<details>
<summary><strong>🔍 Zoom Sync</strong></summary>
<a id="-zoom-sync"></a>

Synchronize **zoom windows** across multiple cards. When you brush-zoom into a time range on one card — or double-click to reset — every other card in the same group adopts the same window. The exact same `tooltip_sync_group` pattern, just for zoom instead of hover.


### Setup

Enable Zoom Sync on each card you want to participate, and give related cards the same Sync Group name:

```yaml
# Card 1 — Energy Production
type: custom:statistics-graph-chart-card
zoom_sync: true
zoom_sync_group: "energy"
entities:
  - entity: sensor.energy_produced

# Card 2 — Energy Consumption (zoom mirrors Card 1)
type: custom:statistics-graph-chart-card
zoom_sync: true
zoom_sync_group: "energy"
entities:
  - entity: sensor.energy_consumed

# Card 3 — Climate (independent zoom)
type: custom:statistics-graph-chart-card
zoom_sync: true
zoom_sync_group: "climate"
entities:
  - entity: sensor.living_room_temperature
```

In this setup, brush-zooming Card 1 zooms Card 2 to the same window — Card 3 keeps its own zoom.

### How It Works

1. You brush-zoom on Card A — once the zoom completes, the start and end of the new window are shared with the rest of the page
2. Every other card with Zoom Sync enabled listens for it
3. If the group matches exactly, the receiving card adopts the same time window. An empty group is a group in its own right: ungrouped cards sync only with other ungrouped cards, and never with a named group
4. Resetting the zoom on any synced card clears the zoom on every card in the group

The time window is shared in real time (timestamps, not pixels) so cards with different `hours_to_show` or `points_per_hour` still land on exactly the same zoomed range.

Pinch zoom *(new in v3.25)* participates too — the pinched window is broadcast **once at gesture end**, not continuously while the fingers move. The same goes for panning a zoomed chart — a one-finger drag *(v4.03)* or Shift + drag with the mouse *(v4.09)*: the window is sent once on release, not while it slides (see [Brush Zoom → Mouse & Touch Behavior](Zoom-Export-and-Tools#-brush-zoom)). And since double-click / double-tap now steps **back one zoom level at a time** (see [Brush Zoom → Zoom History](Zoom-Export-and-Tools#-brush-zoom)), each step is broadcast as well, so every card in the group walks back through the levels together.

[Drill Down](Zoom-Export-and-Tools#-drill-down) *(new in v3.33)* rides the same channel: every drill step and every step back out broadcasts its window, so the group stays on the same period. The receiving cards narrow to that window from the data they already hold — the finer refetch happens on the card you clicked, so set `drill_down: true` on each card you want to fetch detail rather than just follow along.

A date picker or interval picker change arriving from another card — through [`date_picker_group`](General-Settings#option-date_picker_group) or [`interval_picker_group`](General-Settings#option-interval_picker_group), or `sync_group` *(v4.03)* which fills both (see [Picker Group Sync](#-picker-group-sync)) — also clears any drill levels on the receiving card, so a synced period change never leaves a partner card stuck inside an old drilled slice.

### Combining with Tooltip and Scroll Sync

All three sync features use independent groups so you can mix them however you like — for a fully-linked dashboard, give all three the same group name on every card:

```yaml
tooltip_sync: true
tooltip_sync_group: "main"
zoom_sync: true
zoom_sync_group: "main"
scroll_sync: true
scroll_sync_group: "main"
```

The on-card pickers have their own group keys, which the three keys above don't cover — add `sync_group: "main"` *(v4.03)* and the date, interval, Points/Hour and Group By pickers join the same name with one line (see [Picker Group Sync](#-picker-group-sync)).

Timeline mode only. Requires Brush Zooming to be enabled.

</details>

<details>
<summary><strong>↔️ Scroll Sync</strong></summary>
<a id="-scroll-sync"></a>

Synchronize **horizontal scrolling** across cards. Most useful with `max_visible_interval` set so the chart is wider than what's visible — scrolling one card slides every other card in the same group to the matching position.


### Setup

```yaml
# Card 1 — 40 days total, 10 days visible at a time
type: custom:statistics-graph-chart-card
hours_to_show: 960              # 40 days
max_visible_interval: 240       # 10 days visible
scroll_mode: scrollbar
scroll_sync: true
scroll_sync_group: "energy"
entities:
  - entity: sensor.energy_produced

# Card 2 — same setup, scrolls in lock-step
type: custom:statistics-graph-chart-card
hours_to_show: 960
max_visible_interval: 240
scroll_mode: scrollbar
scroll_sync: true
scroll_sync_group: "energy"
entities:
  - entity: sensor.energy_consumed
```

Now dragging the scrollbar (or wheel-scrolling, depending on `scroll_mode`) on one card moves the other to the matching position.

### How It Works

The shared value is a relative scroll position (0–1), not absolute pixels. That means:

- Cards with identical width and `hours_to_show` stay perfectly aligned
- Cards with different sizes still land on the same **relative** point — if you're halfway through Card A's scroll range, Card B jumps to halfway through its own range
- Cards without a scrollable area (`max_visible_interval` not set, or the data isn't wide enough) silently ignore broadcasts

Cards never enter a feedback loop — a card that moves in response to a sync event does not broadcast that movement back.

### Combining with Zoom and Tooltip Sync

Identical group rules to Tooltip / Zoom Sync. Use the same group name across all three for a fully linked experience — hover, zoom and scroll all stay in step.

Timeline mode only.

</details>

<details>
<summary><strong>🎛️ Picker Group Sync</strong></summary>
<a id="-picker-group-sync"></a>

The on-card pickers sync the same way as hover, zoom and scroll: cards sharing a group name follow the same **date period**, **interval**, **Points/Hour** and **Group By** selection, and a receiving card doesn't need to show the picker at all — one visible picker drives the whole group. Each picker has its own group key, and every key is independent:

| Picker | Group key |
|---|---|
| Date picker | [`date_picker_group`](General-Settings#option-date_picker_group) |
| Interval picker | [`interval_picker_group`](General-Settings#option-interval_picker_group) |
| Points/Hour picker | [`pph_picker_group`](General-Settings#option-pph_picker_group) |
| Group By picker | [`group_by_picker_group`](General-Settings#option-group_by_picker_group) |

The per-picker recipes live with the date picker — see [Date Picker → Group Sync](Time-History-and-Comparison#-date-picker).

### One key for all four *(v4.03)*

`sync_group` is a one-key alias for the picker groups: it fills `date_picker_group`, `interval_picker_group`, `pph_picker_group` and `group_by_picker_group` that are left empty. A key you set yourself keeps its own value, so one card can still follow a different group for a single picker. It covers the picker groups only — `tooltip_sync_group`, `zoom_sync_group` and `scroll_sync_group` are set separately.

```yaml
# four keys …
date_picker_group: home
interval_picker_group: home
pph_picker_group: home
group_by_picker_group: home

# … or one
sync_group: home
```

### The controller card as the group driver *(v4.03)*

The natural driver of a picker group is a **Statistics Graph Chart Controller** — a one-row card that contains only the date-picker bar, fetches no data and needs no entities. Add it from the card picker, or turn any card into one with `chart_mode: controller`. A controller card and the chart cards it drives only need this one key:

```yaml
# the controller — one row, no chart
type: custom:statistics-graph-chart-controller
sync_group: home
card_header: Period

# the charts it drives — no picker of their own, just the same group
type: custom:statistics-graph-chart-card
sync_group: home
entities:
  - entity: sensor.living_room_temperature

type: custom:statistics-graph-chart-card
sync_group: home
entities:
  - entity: sensor.living_room_humidity
```

- Calendar periods (D/W/M/Y with ◀ ▶ and the calendar popup) and rolling windows (`1H`, `6H`, `12H`, `24H`, `7D`, `30D` …) share one bar with one active state, plus a ↺ **Reset** button back to the default period
- A chart card that loads after the controller asks for the current period when it connects, so late joiners never start out of step — the selection is remembered per group in the browser
- Chart cards in a controlled group should not show a date picker of their own — if one does, both are masters and the last click wins
- The controller can also host the **Resolution** and **Group By** pickers (`show_pph_picker: true` / `show_group_by_picker: true`); Reset clears those overrides too

Visible modes, Reset, rolling hours, layout and the editor are covered in [Date Picker → Controller card](Time-History-and-Comparison#-date-picker).

</details>
