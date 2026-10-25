# Installation and Quick Start

## 📦 Installation

### HACS (recommended)

1. Open **HACS**
2. Search from the search bar: Statistics Graph Chart Card
3. Install **Home Assistant - Statistics Graph Chart Card**
4. Hard-refresh your browser

HACS installs `translations.js` (the card's 16 interface languages) together with the card file and updates both at once.

### Manual

1. Download `Home Assistant - Statistics Graph Chart Card.js` and `translations.js` from the [latest release](https://github.com/cataseven/Statistics-Graph-Chart-Card/releases/latest)
2. Copy both to `/config/www/` — the card loads `translations.js` from the folder it sits in; without it the card works, but its labels stay in English
3. Add the resource in **Settings → Dashboards → Resources** (the card file only — `translations.js` needs no resource entry):

```yaml
url: /local/Home Assistant - Statistics Graph Chart Card.js
type: module
```

---

## 🚀 Quick Start

```yaml
type: custom:statistics-graph-chart-card
card_header: Living Room
entities:
  - entity: sensor.temperature_living
    name: Temperature
    color: "#ff6b35"
```

> **No YAML needed?** The card has a full visual editor built in. Click the pencil icon on any card in the Lovelace UI to configure everything — including rise/fall colors, trend settings, and number formats — without writing a single line of YAML. See [Visual Editor](Visual-Editor) for details.

---
