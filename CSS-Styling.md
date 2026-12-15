# CSS Styling

## 🎨 CSS Styling with `card_mod`

For users who want to go beyond the built-in styling options, the card exposes a rich set of CSS class names that can be targeted with [`card-mod`](https://github.com/thomasloven/lovelace-card-mod). This is useful for theme integration, per-card overrides, or visual tweaks that aren't available as configuration options (e.g. animated transitions, custom shadows, gradient backgrounds, repeating-pattern overlays).

> **Reliability note** *(v3.32)*: card-mod styles used to disappear on a page reload (F5) or app restart and only come back after re-saving the card — a race between card-mod's style injection and the card's first build ([#268](https://github.com/cataseven/Statistics-Graph-Chart-Card/issues/268)). Fixed: injected styles now survive the card's initial build and every later re-render. If you style the same property both ways — e.g. `card_background_color:` in the config **and** an `ha-card { background: ... }` in card-mod — the built-in option wins, because it is applied as an inline style; pick one, or add `!important` to the card-mod rule.


### Without card-mod: the `styles` option *(v4.05)*

[`styles`](General-Settings#option-styles) takes plain CSS and applies it inside the card — same class names, no card-mod install, no shadow-root juggling:

```yaml
type: custom:statistics-graph-chart-card
entities:
  - entity: sensor.power
styles: |
  .sgc-state-name { font-weight: 400; }
  .sgc-state-value,
  .sgc-state-unit,
  .sgc-state-second { font-weight: 500; }
  ha-card { box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04); }
```

The sheet survives re-renders and visual-editor saves, and the editor has a *Custom CSS* field under Card Settings → **Card Styling**. Two things to know:

- **Card options win.** Anything you set as a card option (`card_background_color`, `card_border_*`, `card_padding`, `card_shadow`, `card_header_color` …) is applied inline, so a `styles` rule for the same property needs `!important` — exactly as with card-mod.
- **card-mod still works** next to it and wins ties, so existing `card_mod:` blocks keep behaving; `styles` is for the rules you no longer want to depend on card-mod for. The CSS is static (no `{{ }}` templates) and cannot reach outside the card.

### Setup

Install **card-mod** from HACS first. Then add a `card_mod:` block to any card config:

```yaml
type: custom:statistics-graph-chart-card
entities:
  - entity: sensor.power
card_mod:
  style: |
    .sgc-plot {
      background: rgba(0, 0, 0, 0.1);
    }
```

### CSS class reference

| Class | Where it appears | What it covers |
|---|---|---|
| **Container** | | |
| `.sgc-card` | Root | Outermost card wrapper. Most card-mod overrides target this. |
| `.sgc-header` | Top of card | Title + icon + battery row. |
| `.sgc-title` | Header | Title text element (wrapped in `.sgc-title-wrap`, which also carries `.pos-left` / `.pos-center` / `.pos-right`). |
| `.sgc-header-icon` | Header | MDI / image icon next to the title. |
| `.sgc-battery-icon` | Header | Battery indicator. |
| `.sgc-state-row-group` | Above/below graph | Wrapper for all state rows, inside `.sgc-state-wrap` (`data-pos="top"` or `"bottom"`). |
| `.sgc-state-row` | Per entity | One row with name + value + dot. |
| `.sgc-state-color` | Per entity | The colored dot. |
| `.sgc-state-name` | Per entity | Entity name text. |
| `.sgc-state-value` | Per entity | Primary value text. |
| `.sgc-state-unit` | Per entity | Unit suffix. |
| `.sgc-state-icon` | Per entity | MDI icon in the state row. |
| `.sgc-state-second` | Per entity | Secondary value next to primary. |
| `.sgc-state-timestamp` | Per entity | Timestamp suffix for record values. |
| `.sgc-state-range` | Per entity | `(min → max)` suffix. |
| **Graph area** | | |
| `.sgc-plot` | Chart container | The SVG/canvas plot region. Target this for chart backgrounds. |
| `.sgc-plot-wrap` | Outer wrapper | Wraps `.sgc-plot` and handles scrolling. |
| `.sgc-svg` | Main SVG | All vector chart elements live here. |
| `.sgc-x-axis` / `.sgc-y-axis` | Axes | Axis `<g>` groups. Both the primary and the secondary (right) Y axis use `.sgc-y-axis` — there is no separate y2 class; the sticky secondary group additionally gets `.sgc-y-axis-sticky`. |
| `.sgc-axis-label` / `.sgc-axis-tick` | Axes | Individual tick labels and tick marks; further qualified by `.sgc-x-label` / `.sgc-y-label` and `.sgc-x-tick` / `.sgc-y-tick` (date labels also get `.sgc-x-date-label`). |
| `.sgc-grid` | Grid lines | The `<g>` wrapping all grid lines. To style the lines themselves target `.sgc-grid-line`, or `.sgc-y-grid-line` / `.sgc-x-grid-line` for one direction only. Grid lines stay a neutral grey on every theme — see *Theme variables* below to tie them to the theme. |
| `.sgc-now-line` | Now indicator | Vertical "now" line. |
| **Tooltip** | | |
| `.sgc-tooltip` | Hover tooltip | The floating box that follows the cursor (Timeline / Scatter). |
| `.sgc-pie-tooltip` | Hover tooltip | Tooltip for Pie / Ranking / Radial Bar / Polar Area / Radar / Heatmap / Calendar. |
| `.sgc-tt-time` | Tooltip header | Timestamp at the top of the tooltip. |
| `.sgc-tt-row` | Tooltip row | One row inside the tooltip. |
| `.sgc-tt-name` / `.sgc-tt-val` / `.sgc-tt-swatch` | Tooltip cells | Name, value, color swatch in the tooltip. |
| `.sgc-pie-tt-row` / `.sgc-pie-tt-dot` / `.sgc-pie-tt-name` / `.sgc-pie-tt-val` | Pie tooltip | Same parts for the canvas-chart tooltip. |
| **Legend** | | |
| `.sgc-legend` | Compact legend | Inline color-key under the graph (inside `.sgc-legend-wrap`). |
| `.sgc-legend-item` | Per entry | One legend item (swatch + name). |
| `.sgc-legend-swatch` | Per entry | The colored swatch. |
| `.sgc-detail-legend` | Detail legend | Grid container for the per-entity stats legend (inside `.sgc-detail-legend-wrap`). |
| `.sgc-detail-legend-entity` | Detail legend | One entity block in the per-entity stats legend; gets `.legend-hidden` when the series is toggled off. Its parts are `.sgc-detail-legend-name`, `.sgc-detail-legend-stats`, `.sgc-detail-stat-label` and, with `unit`, `.sgc-detail-stat-unit`. |
| `.sgc-detail-legend-stats` | Detail legend | One entity's value chips (`legend_stats`, including `live`): each chip is a `span` with a `.sgc-detail-stat-label` caption, the value and, with `unit`, a `.sgc-detail-stat-unit`. |
| `.sgc-detail-stat-unit` | Detail legend | The unit after a value when `legend_stats` includes `unit` *(v4.09)*. It takes the value's colour, size and opacity; to restyle it, use `.sgc-detail-legend-stats .sgc-detail-stat-unit` (a single-class selector loses to the card's own rule). |
| `ha-card.sgc-native-style` | Whole card | Present while [`axis_style: native`](General-Settings#option-axis_style) is set *(v4.04)*. Under it the card colours `.sgc-detail-legend-name` and the direct spans of `.sgc-detail-legend-stats` with `--primary-text-color` — add `!important` if your own rule for those needs to win. |
| **Mode-specific** | | |
| `.sgc-stl-cell` | State Timeline | One state segment in the timeline. Round corners, color, or per-state styling go here. |
| `.sgc-ann-label` | Annotations | Every annotation caption, further qualified by `.sgc-ann-threshold-label`, `.sgc-ann-band-label`, `.sgc-ann-span-label`, `.sgc-ann-event-label`. Useful because in v3.32 label opacity is derived proportionally from the annotation's `opacity` — target these classes (or use `label_opacity`) to override it. |
| `.sgc-ann-threshold` / `.sgc-ann-band` / `.sgc-ann-span` / `.sgc-ann-event` | Annotations | The annotation shapes themselves, drawn into `.sgc-annotations-bg` / `.sgc-annotations-fg`. A span with `under` is drawn inside the `.sgc-series` group of the entity it names and also has the class `.sgc-ann-under` *(v2026.12.3)*. |
| `.sgc-extrema` | Min/Max labels | The `<g>` holding all floating Min/Max value labels on bars / data points. |
| `.sgc-dp-wrap` / `.sgc-dp-bar` | Date picker bar | `.sgc-dp-wrap` is the slot in the card; `.sgc-dp-bar` is the bar itself (variants `.dp-split` — navigator and shortcuts in different zones; this bar wraps onto a second row when they do not fit — and `.dp-center-stacked`). Inner parts include `.sgc-dp-nav`, `.sgc-dp-label`, `.sgc-dp-modes`, `.sgc-dp-preset`, `.sgc-dp-panel`. |
| `.sgc-ip-wrap` / `.sgc-ip` / `.sgc-ip-btn` | Interval picker | `.sgc-ip-wrap` is the slot, `.sgc-ip` the row (with `.align-left` / `.align-center` / `.align-right`), `.sgc-ip-btn` each quick-select button (`.active` on the selected one). |

### Example: Tooltip with a different background than the card

If the card has a transparent background but you want a solid tooltip:

```yaml
card_mod:
  style: |
    .sgc-card {
      background: transparent;
      box-shadow: none;
    }
    .sgc-tooltip,
    .sgc-pie-tooltip {
      background: rgba(20, 20, 20, 0.95) !important;
      border: 1px solid rgba(255, 255, 255, 0.1);
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
      backdrop-filter: blur(8px);
    }
    .sgc-tt-time,
    .sgc-pie-tt-row .sgc-pie-tt-name:first-child {
      color: #4A90D9;
      font-weight: 600;
    }
```

### Example: Vertical dashed-bar background (Unifi-style)

Paint a repeating gradient pattern behind the chart:

```yaml
card_mod:
  style: |
    .sgc-plot {
      background-image: repeating-linear-gradient(
        to right,
        rgba(255, 255, 255, 0.08) 0px,
        rgba(255, 255, 255, 0.08) 2px,
        transparent 2px,
        transparent 7px
      );
    }
```

Tweak the stripe width (the `2px` value) and spacing (the `7px` value) to taste.

### Example: Pulse animation on a record-tracking state row

```yaml
card_mod:
  style: |
    @keyframes sgc-pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.6; }
    }
    .sgc-state-color {
      animation: sgc-pulse 2s ease-in-out infinite;
    }
```

### Example: Theme-aware accent for the header

```yaml
card_mod:
  style: |
    .sgc-title {
      background: linear-gradient(90deg, var(--primary-color), var(--accent-color));
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
```

### Theme variables *(v4.03)*

The card takes its colours from Home Assistant's theme, so a custom theme restyles it without any card-mod. Text, axes, legend, tooltip and fonts have always followed the theme; since v4.03 the remaining accents do too:

| Part of the card | Theme variable |
|---|---|
| Active / hovered buttons of the date picker and interval picker (text) | `--text-primary-color` |
| Bar hover outline | `--primary-text-color` |
| Zoom brush edges and label | `--primary-color` |
| Trend arrows and the tooltip's Δ (delta) rows | `--success-color` / `--error-color` — Home Assistant's own green and red on the default theme (candlestick change rows keep the candle's own colours) |
| Labels inside State Timeline bands and state strips | dark or light text, picked automatically from the band's own colour |

Grid lines are the one exception: they keep a neutral grey that works on light and dark themes alike. The quickest way to change that is [`axis_style: native`](General-Settings#option-axis_style) *(v4.03)*, which draws the labels in `--primary-text-color` and the grid in `--divider-color` exactly like Home Assistant's own charts — and *(v4.04)* puts the per-entity legend's names and values on `--primary-text-color` as well, so that part needs no card-mod either. To tie only the grid to the theme, set the grid colour options in the card config — no card-mod needed:

```yaml
x_grid_color: var(--divider-color)
y_grid_color: var(--divider-color)
```

or, with card-mod, target the grid line classes (add `!important` so the rule also wins when `x_grid_color` / `y_grid_color` are set, because those are applied inline):

```yaml
card_mod:
  style: |
    .sgc-grid-line {
      stroke: var(--divider-color) !important;
    }
```

Style, width and opacity of the grid are options too — see [`x_grid_color`](General-Settings#option-x_grid_color) and [`y_grid_color`](General-Settings#option-y_grid_color) and their neighbours.

### Notes

- All classes are stable across releases, but new ones may be added — existing ones won't be renamed without a version bump in the release notes.
- Shadow DOM: card-mod handles it transparently; without card-mod, use the [`styles`](General-Settings#option-styles) option *(v4.05)* — it puts your CSS inside the right shadow root for you.
- The `!important` flag is often needed when overriding tooltip / popup styles since the card sets them inline.
