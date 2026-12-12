# RuneScape: Dragonwilds Pixel Data

Sprite and asset reference data for RuneScape: Dragonwilds, compiled from [dragonwildsguide.com](https://dragonwildsguide.com).

## Contents

- **Items**: Item sprite data with sprite IDs, frame counts, and dimensions
- **NPCs**: NPC sprite data with frame counts and dimensions
- **UI**: UI element specifications (inventory grids, skill buttons, etc.)

## Links

- **Full Guide & More**: [https://dragonwildsguide.com](https://dragonwildsguide.com)
- **Wiki**: [https://dragonwildsguide.com/wiki](https://dragonwildsguide.com/wiki)

## Installation

```bash
npm install runescape-dragonwilds-pixel-data
```

## Usage

```javascript
const { ASSETS } = require('runescape-dragonwilds-pixel-data');

// Get item data
const ancientRelic = ASSETS.items.ancient_relic;

// Get NPC data
const emberwood = ASSETS.npcs.emberwood_guid;
```

## Data Source

Reference data compiled by [dragonwildsguide.com](https://dragonwildsguide.com).

## Contributing

Contributions are welcome! Please open an issue or pull request.

## License

MIT
