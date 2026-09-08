# Statistics Graph Chart Card

### This wiki was originally written by [@andyblac](https://github.com/andyblac) and is maintained here with his permission. Thanks him for his great contribution.

A feature-rich custom card for [Home Assistant](https://www.home-assistant.io/) that combines a time-series graph with live state rows in a single card. It has no external dependencies and can be configured through either the visual editor or YAML.

> [!NOTE]
> **Source availability** — this card is distributed as a **minified/protected bundle**. The readable source code is not published, so the repository is not set up for external code review or pull requests. Bug reports and feature requests are very welcome in [Issues](https://github.com/cataseven/Statistics-Graph-Chart-Card/issues) — that is how every feature in this card has been shaped so far. Please factor this in when deciding whether to install. The card is free to use and installs via GitHub/HACS under a custom proprietary license — see [LICENSE](https://github.com/cataseven/Statistics-Graph-Chart-Card/blob/main/LICENSE) for the terms.

![Statistics Graph Chart Card preview](https://raw.githubusercontent.com/cataseven/Statistics-Graph-Chart-Card/main/images/editor22.png)

## Start here

- [Installation and Quick Start](Installation-and-Quick-Start)
- [Configuration](Configuration)
- [Chart Modes](Chart-Modes)
- [Examples](Examples)
- [Visual Editor](Visual-Editor)
- [Complete feature list](Features)

## What's new in v4.03

- **State strips** — `graph_type: state_strip` draws an entity's states as coloured bands under the X axis of a Timeline card: [Chart Modes](Chart-Modes#state-strips-new-in-v403)
- **Controller card** — `custom:statistics-graph-chart-controller`, a chart-less date-picker bar (with 1H / 6H / 12H rolling windows and a Reset button) that drives every card sharing its `sync_group`: [Time, History and Comparison](Time-History-and-Comparison#controller-card--pickers-without-a-chart-v403)
- **Crosshair pins** — `crosshair: true` pins the tooltip on tap; two pins show the change between two points in time: [Zoom, Export and Tools](Zoom-Export-and-Tools#-crosshair-pins)
- **Annotations follow attributes** — entity-driven `span` / `event` annotations can match an attribute value: [Zoom, Export and Tools](Zoom-Export-and-Tools#-annotations)
- **Bar corner radius** — `bar_corner_radius` sets the rounding yourself, and stacked bars round as one: [General Settings](General-Settings#chart)
- **`sync_group`** — one key fills every picker group on a card: [Multi-Card Sync](Multi-Card-Sync)

The [complete feature list](Features) covers everything else.

## Find answers quickly

- [Choose a chart mode](Chart-Mode-Chooser)
- [Find a YAML option](Option-Index)
- [Find an example by goal](Example-Finder)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)

## Feature guides

- [Time, History and Comparison](Time-History-and-Comparison)
- [Data Sources and Math](Data-Sources-and-Math)
- [Layout and Appearance](Layout-and-Appearance)
- [Zoom, Export and Tools](Zoom-Export-and-Tools)
- [Multi-Card Sync](Multi-Card-Sync)
- [Templates](Templates)

## Advanced documentation

- [CSS Styling](CSS-Styling)
- [Reference](Reference)

## Project links

- [Project repository](https://github.com/cataseven/Statistics-Graph-Chart-Card)
- [Latest release](https://github.com/cataseven/Statistics-Graph-Chart-Card/releases/latest)
- [Issues](https://github.com/cataseven/Statistics-Graph-Chart-Card/issues)

If the card is useful to you, consider starring the repository or [supporting development](https://www.buymeacoffee.com/cataseven).
