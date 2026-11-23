# Troubleshooting and FAQ

## Quick checks

1. Confirm the card is installed and the browser was hard-refreshed. See [Installation](Installation-and-Quick-Start#-installation).
2. Start from the [minimal configuration](Installation-and-Quick-Start#-quick-start).
3. Check that the entity or statistic exists and returns the kind of data the selected chart expects.
4. Open the browser console for warnings from the card or Home Assistant.

## The card does not appear

- Confirm the resource is loaded as a JavaScript module.
- For a manual installation, verify the file path and resource URL match exactly.
- Hard-refresh the browser after installing or replacing the JavaScript bundle.
- Confirm the YAML type is `custom:statistics-graph-chart-card`.

See [Installation and Quick Start](Installation-and-Quick-Start).

## The card's labels stay in English

The editor, tooltip labels and messages follow your Home Assistant language (16 languages) when `translations.js` sits in the same folder as the card file. HACS installs both files together; after a manual installation copy `translations.js` from the same release next to the card file — it needs no resource entry — and hard-refresh the browser. Keep both files on the same version: the card prints a console warning when they differ. Without `translations.js` the card works in English only and says so once in the browser console. To pin a language other than the dashboard's, use [Card Settings → Localization](General-Settings#card) (`language:`).

## The chart appears but contains no data

- Confirm the entity has recorded history in Home Assistant.
- Numeric chart modes require numeric states unless you configure a [State Map](Reference#-state-map).
- If plotting an attribute, verify the attribute name and nested path. See [Attribute Reading](Examples#-attribute-reading).
- For statistics without a normal entity, use `statistic_id`. See [External Statistics](Data-Sources-and-Math#-external-statistics).
- For forecast or array data, configure the attribute's time and value fields. See [Attribute Data Source](Data-Sources-and-Math#-attribute-data-source).

## Short ranges work, but long ranges are empty

Long views can use Home Assistant's long-term statistics. The entity should normally declare a suitable `state_class`. Imported statistics may require an explicit `statistic_id`.

- [Long-Range Views](Time-History-and-Comparison#-long-range-views)
- [External Statistics](Data-Sources-and-Math#-external-statistics)
- [Auto Scale Points](Reference#-auto-scale-points)

## Lines bridge outages or contain unexpected gaps

Home Assistant reports sensor outages as `unavailable` or `unknown`.

- Enable `break_on_null` when long outages should create visible breaks.
- Leave it disabled when the last known value should carry forward.
- Use `carry_forward_ms` only when you need an explicit threshold.

See [Break on Gaps](Data-Sources-and-Math#-break-on-gaps).

## `change_ignore_zero` shows a huge bar for a utility_meter

With `aggregate_func: change` and `change_ignore_zero: true`, the card recomputes the change from the statistics `state` column so that transient `0` readings are not counted as consumption. Since v4.03 that recomputed value can never exceed Home Assistant's own `change` for the same row, so the card cannot show consumption Home Assistant did not count. Periodic utility meters — helpers with a `meter_period`, or any sensor whose `state` column keeps dropping between rows — use Home Assistant's `change` directly, because their state is a per-period counter rather than a running total. Cumulative counters keep the transient-zero protection.

A bar that remains therefore never exceeds the change Home Assistant itself recorded for that period. See [`change_ignore_zero`](Entity-Settings#option-change_ignore_zero).

## The chart is slow or too dense

- Enable `auto_scale_points`.
- Increase the grouping interval with `group_by`.
- Reduce `points_per_hour`.
- Avoid drawing labels or points for an extremely dense series.
- Use a visible scrolling window for large history ranges.

See [Auto Scale Points](Reference#-auto-scale-points), [On-Card Resolution Pickers](Data-Sources-and-Math#-on-card-pickers-pointshour--group-by), and [Scrollable Graph](Examples#-scrollable-graph).

## A scrollable chart opens tiny inside a browser_mod popup

A card with `max_visible_interval` keeps its wide scrolling drawing to itself and takes exactly the width its container gives it *(v4.03)* — it never widens a layout, a flex pane or the editor preview. A popup that sizes itself from its content (browser_mod and similar popup cards) therefore opens at the popup's minimum width. Give the popup a width — for example `--mdc-dialog-min-width` — and the card fills it; the horizontal scrolling works as usual inside.

See [Scrollable Graph](Examples#-scrollable-graph).

## Forecast or future data is missing

- Use [Attribute Data Source](Data-Sources-and-Math#-attribute-data-source) when the entity exposes an array of future points.
- Use [Forecast Horizon](Time-History-and-Comparison#-forecast-horizon) when recorded values predict a future time.
- Use `graph_start: tomorrow` for next-day price or forecast views.
- Verify whether timestamps are ISO text, epoch seconds, epoch milliseconds, or categorical units.

## Synced cards do not move together

- Group names must match exactly.
- The cards must be present on the same loaded dashboard view.
- A date-picker receiver can specify only `date_picker_group` (or `sync_group` *(v4.03)*); one card needs the visible picker — a chart card with `show_date_picker: true` or a Controller card *(v4.03)*.
- Tooltip, zoom, scroll, interval, points/hour, group-by, and date-picker groups are independent.

See [Multi-Card Sync](Multi-Card-Sync) and [Date Picker Group Sync](Time-History-and-Comparison#-date-picker).

## Cards on an older version ignore 1H/6H/12H from a controller

The `last_1h`, `last_6h` and `last_12h` rolling modes (buttons `1H`, `6H`, `12H`) exist since v4.03. A chart card still running an older card version does not know them: when a controller selects one of them, that card keeps its own mode and follows only the offset. Update the card and hard-refresh every browser (and the companion app) so all cards in the group run the same version — the calendar modes and the other rolling modes sync as before in the meantime. The same goes for `last_2y`, `last_3y` and `last_5y` (buttons `2Y`, `3Y`, `5Y`), which arrived in v4.04. `last_15m` and `last_30m` (buttons `15m`, `30m`) arrived in v4.09: a card on an older version ignores them and stays on its own period until it is updated.

See [Date Picker Group Sync](Time-History-and-Comparison#-date-picker).

## Does opening *Add card* reset the dashboard period?

No. A controller that has no remembered selection yet — the editor preview when you add one, or the first use in a browser — asks its group for the current period before it broadcasts anything *(v4.03)*. Opening the card picker leaves a live dashboard on the period it was showing.

See [Multi-Card Sync](Multi-Card-Sync).

## An option disappeared from the visual editor

The editor hides controls that do not apply to the current chart mode or parent-toggle state. Hidden controls remain in the configuration and return when they become relevant.

Since v3.32 that hiding is per field, not per section: a heading disappears once every field under it is hidden, a tab once all of its sections are, and if the tab you were on is the one that went away you are moved to the first surviving tab. Nothing is dropped — a hidden control keeps its YAML value and reappears when you switch back to a mode that uses it.

See [Dynamic Editor Behavior](Visual-Editor#-dynamic-editor-behavior).

## Two features conflict

Known intentional interactions include:

- Date Picker and Energy Date Sync cannot be enabled together.
- Rise/Fall Colors and Color Thresholds cannot be combined on the same entity.
- Auto Scale keeps the configured scale when an entity uses `offset`, `forecast_horizon`, or `data_attribute`.
- Sparkline mode removes card chrome and ignores controls that cannot be rendered compactly.

See [Option Interactions](Visual-Editor#option-interactions).

## The axes and grid look fainter than Home Assistant's own charts

That is the card's default look: axis labels use the theme's secondary text colour with some transparency, and the grid is a faint neutral grey, so the data stands out. To match the core `statistics-graph` card next to it, set [`axis_style: native`](General-Settings#option-axis_style) *(v4.03, widened in v4.04)*: labels and date markers then use `--primary-text-color` at 12 px and the grid uses `--divider-color`, the same theme variables Home Assistant's charts use, so the card switches with light and dark themes. Any axis or grid option you set explicitly still wins. *(v4.04)* `native` brings the [per-entity legend](Layout-and-Appearance#-per-entity-legend-stats) into line too — its entity names and stat values move to `--primary-text-color` at full strength and the values grow to 12 px — so a card already on `native` will look a little bolder below the graph than it did in v4.03. There is no legend-only switch, so `axis_style: subtle` is the only way back to the dimmer legend; the compact legend was already themed and does not change. In the visual editor: Card Settings → Card Styling → *Axis Style*.

## Short spikes look lower on long date-picker views

Week, Month and other views longer than a day, and days older than about 10 days, are drawn from Home Assistant's long-term statistics. Those store 5-minute averages, so a burst of a few seconds (a boiler firing, a pump starting) shows as a much lower bump. Day views of the last 10 days read raw recorder history and keep the real height *(v4.04)*. To see the peak on long views, set `aggregate_func: max` on the entity; to force raw history while the recorder still has the data, set `data_source: history`. See [Auto-Routing to Long-Term Statistics](Time-History-and-Comparison#auto-routing-to-long-term-statistics).

## card-mod styles disappear after a reload

Fixed in 3.32 ([#268](https://github.com/cataseven/Statistics-Graph-Chart-Card/issues/268)). The card used to rebuild its insides on the first history fetch and drop anything card-mod had already injected, so styling survived only until the next page refresh. It now carries elements injected by other tools across that first build, and it only writes the individual style properties its own `card_*` options set instead of rewriting the whole `style` attribute of `ha-card`.

If the same property is set both ways — `card_background_color:` in the config **and** `ha-card { background: ... }` via card-mod — the built-in option wins, because the card writes it as an inline style. Use one or the other, or add `!important` to the card-mod rule.

## Home Assistant logs "invalid authentication" for the card

Since v4.03 raw history is requested over the WebSocket connection, the same way Home Assistant's own history cards load it. The connection is authenticated once, so an access token expiring mid-session (or a laptop waking from sleep) no longer produces *"Login attempt or request with invalid authentication"* entries from the card, and nothing needs to be configured. On a Home Assistant build too old to know the WebSocket history command, the card falls back to the REST history API.

`debug_fetch: true` shows the transport of every fetch (`ws` / `rest`) in the browser console if you want to confirm which path a card is using.

## I found a bug or need a feature

The distributed bundle is minified and readable source is not published. Report reproducible problems or feature requests in [project Issues](https://github.com/cataseven/Statistics-Graph-Chart-Card/issues), including the card YAML, Home Assistant version, card version, browser console errors, and a screenshot where useful.

For anything involving data loading, set `debug_fetch: true` on the card and include the console output in the report — it logs every backend fetch with its path, row count, duration, and cache hits, which makes the report far more actionable.

---

## Related pages

- [Installation and Quick Start](Installation-and-Quick-Start)
- [Configuration](Configuration)
- [Option Index](Option-Index)
- [Example Finder](Example-Finder)
- [↑ Back to top](#troubleshooting-and-faq)
