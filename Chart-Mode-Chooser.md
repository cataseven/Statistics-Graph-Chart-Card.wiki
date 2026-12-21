# Chart Mode Chooser

Choose a chart by the question you want the dashboard to answer. Follow the mode link for setup details and YAML.

| I want to… | Recommended mode | Best suited to | Entity guidance |
|---|---|---|---|
| Plot one or more values over time | [Timeline](Chart-Modes#timeline-default) | Temperature, power, humidity, prices, counters | One or more entities |
| Show open, high, low, and close per bucket | [Candlestick](Chart-Modes#candlestick-ohlc) — *Timeline mode, `graph_type: candlestick` per entity* | Price ranges or any bucketed variation | One or more numeric entities |
| Compare one value against another | [Scatter](Chart-Modes#scatter) | Correlation between sensors | One X entity, one or more Y entities with the same unit |
| Show each entity's share of a total | [Pie](Chart-Modes#pie-chart) | Energy use, category proportions | One or more entities |
| Rank entities from highest to lowest, or list them in a fixed order | [Ranking](Chart-Modes#ranking) | Appliance consumption or room comparisons | One or more entities |
| See value intensity by day and hour | [Heatmap](Chart-Modes#heatmap) | Occupancy, usage, temperature patterns | One entity |
| See values in a weekly calendar grid | [Calendar](Chart-Modes#calendar) | Daily totals and long-range patterns | One entity |
| Compare progress within individual ranges | [Radial Bar](Chart-Modes#radial-bar) | Targets, percentages, normalized sensors | One or more entities with bounds |
| Show live values on needle dials | [Gauge](Chart-Modes#gauge) | Current temperature, pressure, battery, speed | One or more entities with useful bounds |
| Compare magnitudes around a circle | [Polar Area](Chart-Modes#polar-area) | Category comparisons where radius matters | One or more entities |
| Compare several dimensions as a profile | [Radar](Chart-Modes#radar) | Multi-metric room or device profiles | At least three entities |
| Show categorical state changes over time | [State Timeline](Chart-Modes#state-timeline) | HVAC modes, occupancy, alarms, media activity | One or more state entities |
| Put device states under my curves to see *why* a value moved *(v4.03)* | [State Strips](Chart-Modes#state-strips-new-in-v403) — *Timeline mode, `graph_type: state_strip` per entity* | AC or heating runtime, open doors, presence lined up with temperature or power | Numeric entities plus one or more state entities drawn as strips |
| Show a distribution's min, quartiles, median, and max | [Box Plot](Chart-Modes#box-plot-new-in-v321) | Daily temperature spread or variability | One or more dense numeric series |
| Explain positive and negative contributions to a total | [Waterfall](Chart-Modes#waterfall-new-in-v321) | Budgets, energy balance, import/export | One or more additive/subtractive entities |
| Show how often values fall into ranges | [Histogram](Chart-Modes#histogram-new-in-v321) | Frequency distributions | One or more numeric entities |
| Drive a whole dashboard from one control bar *(v4.03)* | [Controller](Chart-Modes#controller-new-in-v403) — *`custom:statistics-graph-chart-controller`, or `chart_mode: controller` on any card* | One date-picker bar — calendar periods and rolling windows — for every chart card sharing a `sync_group` | No entities — the chart cards it drives keep their own |

## Still unsure?

- Start with [Timeline](Chart-Modes#timeline-default) for ordinary history.
- Use [State Timeline](Chart-Modes#state-timeline) for non-numeric states — or keep Timeline and add them as [State Strips](Chart-Modes#state-strips-new-in-v403) under a numeric graph *(v4.03)*.
- Want one picker bar for the whole dashboard? Add a [Controller](Chart-Modes#controller-new-in-v403) card and give it and the chart cards the same `sync_group` *(v4.03)*.
- Check the [compatibility matrix](Chart-Modes#chart-mode-compatibility) before combining a mode with axes, zoom, scrolling, offsets, or annotations.
- Browse the [Example Finder](Example-Finder) for configurations organized by goal.
- Switching modes is cheap to try. Since v3.32 the visual editor hides the options a mode cannot use, down to the individual field — a section heading disappears once everything under it is hidden, a tab once all of its sections are, and you are moved to the first surviving tab. Nothing is deleted: a hidden option keeps its YAML value and comes back when you switch to a mode that uses it.

---

## Related pages

- [Chart Modes](Chart-Modes)
- [Example Finder](Example-Finder)
- [Examples](Examples)
- [Configuration](Configuration)
- [Multi-Card Sync](Multi-Card-Sync)
- [↑ Back to top](#chart-mode-chooser)
