# Chunkloader Mod for Minecraft 1.21.10

A Fabric mod that keeps chunks loaded with fake players while providing live HUDs and map controls for monitoring without relying on real players.

## Highlights

- **Dual mode**: Fakeplayer (mob spawning + simulation distance) or Chunkplayer (chunk tickets only)
- **Visual markers & HUDs**: Color-coded markers, live Simulation/Chunkplayer HUDs, and interactive chunk map
- **Interactive map**: Terrain-rendered chunk map with controls for toggling, radius adjustments, and mode switch
- **Resilient config**: Per-world JSON file with backups, limits, and auto-restoration

## Requirements & Installation

1. Fabric Loader 0.17.3
2. Fabric API compatible with Minecraft 1.21.10
3. Place the mod JAR from `build/libs/` into the server's `mods/` folder after running `./gradlew build` (or `gradlew.bat build` on Windows)

## Key Controls (Client-side)

| Key | Function |
|-----|----------|
| F6 | Toggle Simulation Status HUD |
| F7 | Toggle Chunkplayer Status HUD |
| F8 | Open Disabled Chunkloaders List |

All keybindings are configurable under Minecraft's `Controls > Miscellaneous` section.

## Core Commands (in-game reference only)

The `/fakeplayer` (alias `/fp`) command group exposes everything you need for runtime control:
- `add`, `remove`, `list`, `info` for entries and details
- `toggle`, `setradius`, `setmobspawning`, `namevisible`, `visualize` for individual chunkloaders
- `enableall`, `disableall`, `removeall` for system-wide adjustments
- `reload`, `stats` for maintenance and monitoring (stats includes performance data)

(For the full list, open the in-game Commands screen under the Chunkloader menu.)

## Configuration

**File:** `<world-directory>/chunkloader_config.json`

```json
{
  "chunkloaders": [
    {
      "x": 0,
      "z": 0,
      "blockX": 8,
      "blockY": 64,
      "blockZ": 8,
      "name": "Fakeplayer1",
      "enabled": true,
      "nameVisible": true,
      "chunkRadius": 2,
      "allowMobSpawning": true,
      "dimension": "minecraft:overworld"
    }
  ]
}
```

**Key fields:**
- `chunkRadius`: 0–3 (0 = 1 chunk, 3 = 49 chunks)
- `allowMobSpawning`: `true` for Fakeplayer mode, `false` for Chunkplayer mode
- `nameVisible`, `enabled`, `dimension`, coordinates, and block offsets

Backups are created automatically (up to 5 files, timestamped) and restored if corruption is detected. Each world keeps an independent config.

## Monitoring & Visualization

- **Simulation Status HUD** (F6): Displays whether you're within the simulation distance of an active fakeplayer
- **Chunkplayer Status HUD** (F8): Shows chunk ticket coverage and radius for chunkplayers
- **Interactive chunk map**: Terrain-rendered map with loaded chunks, overlapping areas, and hover tooltips with action buttons

Real-time markers are color-coded: green for active Fakeplayers, blue for Chunkplayers, red when disabled.

## Permissions & Access

- Built-in permission system via `chunkloader_permissions.json`
- OPs can grant/revoke permissions at runtime using `/fakeplayer permission grant|revoke <player>`
- Fallback to OP-level checks when permission system is unavailable

## Build & Development

```sh
./gradlew build    # Linux/macOS
gradlew.bat build  # Windows
```

The mod JAR is produced under `build/libs/` after a successful build. Use `./gradlew runClient` for local testing.

## Notes

- Fakeplayers never break blocks or use items
- Name lookups are case-insensitive and suggest alternatives
- The system prevents overlapping chunkloaders and warns when positions conflict
- Works across Overworld, Nether, and End dimensions
- Default radius/SD is 0 (1 chunk) for new chunkloaders

## Credits

- Chunk map design inspired by [SuperMartijn642](https://github.com/SuperMartijn642)
