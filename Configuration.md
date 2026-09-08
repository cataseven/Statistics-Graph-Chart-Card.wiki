# Configuration

The configuration reference mirrors the card's visual editor. Since **v3.34** the editor has three top-level panels — **Chart Settings**, **Card Settings** and **Entities** — with a live search box above them that filters every setting, entity options included.

![Editor overview](wiki-images/editor-overview.png)

## Chart Settings

Chart Mode plus everything about the chart itself — data window, overlays, axes, and calendar behavior.

- [Chart](General-Settings#chart)
- [Overlay](General-Settings#overlay)
- [X Axis](General-Settings#x-axis)
- [Y Axis](General-Settings#y-axis)
- [Calendar](General-Settings#calendar)

> **Controller mode** *(v4.03)*: Chart Mode → **Controller** (or `chart_mode: controller`, the same thing as the *Statistics Graph Chart Controller* card from the card picker) turns the card into a chart-less picker bar that drives every card sharing its [`sync_group`](General-Settings#option-sync_group). The editor then shows only the [Calendar](General-Settings#calendar) tab (Sync Group, Reset Button, Visible Modes, Default Mode, Window Step, alignment), the [Overlay](General-Settings#overlay) tab reduced to the Resolution / Group By pickers, and the Card Settings panel — the Entities panel is hidden. See [Date Picker → Controller card](Time-History-and-Comparison#-date-picker).

## Card Settings

Everything about the card around the chart — all documented in the [Card](General-Settings#card) section:

- Header & Icon
- Card Styling
- Localization

[Open the complete General Settings reference →](General-Settings)

## Entities

![Entity Settings tabs](wiki-images/entity-settings.png)

Options applied to each configured entity or statistics series.

- [General](Entity-Settings#general)
- [Graph](Entity-Settings#graph)
- [Basic](Entity-Settings#basic)
- [State Row](Entity-Settings#state-row)
- [Colors](Entity-Settings#colors)
- [Advanced](Entity-Settings#advanced)

[Open the complete Entity Settings reference →](Entity-Settings)

---

## Related pages

- [Home](Home)
- [General Settings](General-Settings)
- [Entity Settings](Entity-Settings)
- [Visual Editor](Visual-Editor)
- [Option Index](Option-Index)
- [↑ Back to top](#configuration)
