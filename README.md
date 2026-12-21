# Viblivion Mods

Watch rain and snow cross the road ahead, locate NPCs on a live map, and tune gameplay from the Mods tab. The community catalog includes compatibility packages and a separate **Examples** category for learning how mods work.

[Harvesting and travel](#harvesting-and-travel) · [Weather](#weather) · [NPC Atlas](#npc-atlas) · [Compatibility](#compatibility) · [Examples](#examples) · [Gameplay and navigation](#carry-capacity-and-navigation) · [Overlays](#actor-and-script-overlays)

**[Browse releases](https://github.com/EchoEclipseWolf/viblivion-mods/releases)** · **[Tutorials](#tutorials)** · [Community catalog](https://echoeclipsewolf.github.io/viblivion-mods/catalog.json) · [Development feed](#development-feed)

## Install or update

1. In Viblivion, open **F11 → Mods → Online mods** and select a mod.
2. Choose **Install** or **Update**. Return to **Mods** to enable it and adjust its settings.
3. If an update is missing, open **Repositories → Refresh catalog**.

For a manual install, download the individual mod ZIP from its release. Extract it into its own folder under `native-mods` beside the game executable. For example, the manifest for Actor Inspector belongs at `native-mods/actor-inspector/mod.ini`.

## Harvesting and travel

### Area Harvest 1.3

Pick one plant to harvest a chain of nearby plants. Green means you got an ingredient. Red means the plant yielded nothing.

Each glow lasts three seconds. In F11, adjust **Distance between plants** to control how far the chain can reach from each plant. Version 1.3 expands the range to 50–1,000 units in steps of 25. The default is 150.

Requires a Viblivion build with Luau 1.0, actions 1.4 and world 1.1, settings 1.2 and mod-page 1.2.

![Area Harvest 1.2 showing red and green plant highlights in the Imperial City Market District](art/area-harvest-1.2.png)

*The screenshot shows the highlights in Area Harvest 1.2.*

[Download Area Harvest 1.3](https://github.com/EchoEclipseWolf/viblivion-mods/releases/download/gameplay-2026-12-21/area-harvest-1.3.zip)

### Hero's Path 1.2

Replay your travels across Cyrodiil and its cities. Version 1.2 shows the places you knew and your quest targets at the time, with a flash when you arrive by magic.

Open the world map and choose **Play**. Drag the red bar to jump to a moment in the trip. On an Xbox controller, click the left stick to toggle the trail and press Y to play or pause. F11 lets you adjust trail width and opacity. Hiding the trail keeps recording on.

Requires a Viblivion build with Luau 1.0, world-map 1.2, settings 1.2 and mod-page 1.2.

![Hero's Path 1.2 replaying a magical arrival in the Imperial City on the world map](art/heros-path-1.2-arrival.png)

[Download Hero's Path 1.2](https://github.com/EchoEclipseWolf/viblivion-mods/releases/download/gameplay-2026-12-21/heros-path-1.2.zip)

## Weather

| **World-space Rain 1.1** | **World-space Snow 1.2** | **Fire Meteors 1.1** |
| --- | --- | --- |
| ![Rain streaks fall across a mountain road beneath dark clouds](art/world-rain-1.1.png) | ![Snowflakes at different distances on the mountain road](art/world-snow-1.2.png) | ![A glowing meteor falls through the snow while sparks rise from an impact](art/fire-meteors-1.1.png) |
| Rain falls in vertical trails and splashes where it lands. The shower extends ahead as you ride. | Snow falls around you and along the road ahead as you ride. | Turn snowfall into a meteor shower, or keep the snow and watch meteors burst into sparks alongside it. |

To see snow and meteors together, choose **Fire Meteors → Snow interaction → Same Time**. Tune the density and fall speed of rain and snow separately.

[Download the weather mods](https://github.com/EchoEclipseWolf/viblivion-mods/releases/tag/weather-2026-12-14)

### World-Space-Snow Blizzard 2.1

Gusts sweep powder across the road. At Bruma’s gate, flakes catch the wind again as they clear the rock. They still swirl along the taller city wall.

**[Watch Blizzard’s Wind paths (22 seconds, MP4)](https://echoeclipsewolf.github.io/viblivion-mods/art/world-snow-blizzard-2.1-wind-paths.mp4)**

![At the Bruma gate, flakes collect in a column above the rock in 2.0 on the left and clear its edge in 2.1 on the right](art/world-snow-blizzard-2.1-bruma.png)

Install **World-Space-Snow Blizzard** in **F11 → Mods → Online mods**. To keep regular snowfall, leave **World-space Snow** on **Override** and **Blizzard** on **Same Time**. Try **Blizzard view → Wind paths** to see the gusts, then switch back to **Snow**.

Classic runs automatically if GPU support is unavailable. The GPU changes shown above require a matching game build with scene particles 1.1. Restart once after updating the game.

[Download Blizzard 2.1](https://github.com/EchoEclipseWolf/viblivion-mods/releases/download/world-snow-blizzard-2.1/world-snow-blizzard-2.1.zip) · [Renderer requirements and controls](https://github.com/EchoEclipseWolf/viblivion-mods/releases/tag/world-snow-blizzard-2.1)

## NPC Atlas

**Version 1.1 · Windows x64**

Search a live map of Cyrodiil for NPCs. Select a marker to see that character’s location, level and activity. Enable **F11 → Mods → NPC Atlas** and open `http://127.0.0.1:8765/` on the game computer.

**Network visibility** — Other devices on your local network can see your position and NPC data without a password by default. Use a trusted network or set `loopback = 1` under `[server]` in the package’s `config.ini` before launch.

![A search on the Cyrodiil map selects an innkeeper and displays his location, activity and attributes](art/npc-atlas-1.1.png)

[Download NPC Atlas and read the setup guide](https://github.com/EchoEclipseWolf/viblivion-mods/releases/tag/npc-atlas-1.1)

## Compatibility

Install only the packages your plugins need, then restart Viblivion. These Luau packages require a build with script commands and ESP readers. Install the original plugins separately.

| **Oblivion Magic Extender 0.5** | **AddActorValues 1.1** |
| --- | --- |
| ![OBME reads two Longstride base costs of 0.10 and 0.05 in Av Latta Magicka](art/obme-0.5.png) | ![A saved resistance value rises from zero to 100 and returns to zero after the ability is removed](art/add-actor-values-1.1.png) |
| Reads OBME v1 spell records and handles supported effect scripts, including those used by Av Latta Magicka. | Lets compatible plugins define custom actor values, such as petrification resistance, and save their modifiers. |

| **MenuQue 0.2** | **File and Editor Compatibility 1.0** |
| --- | --- |
| ![The Av Latta Magicka settings page in LINK, with Total Magicka at the top](art/menuque-0.2.png) | ![Startup rules for alternate masters, baked terrain and CSE diagnostics](art/file-compat-1.0.png) |
| Lets compatible scripts read and change menu controls. Includes GetSkillForm for extended skills. | Recognizes alternate master names and baked MergedLOD placements and reports editor diagnostics. |

The charts show results from Av Latta Magicka 1.26.2. The menu screenshot shows its settings in LINK. MenuQue includes the newer `GetSkillForm` command. Extended skills also require AddActorValues.

[Download the four compatibility packages](https://github.com/EchoEclipseWolf/viblivion-mods/releases/tag/compatibility-2026-12-14)

## Examples

Choose **F11 → Mods → Online mods → Category → Examples** to find these learning projects. For a standalone sample, try **Luau Combat Journal**. For World Notebook or the C++ journal, install **World Framework** first and restart the game. The published framework is for Windows x64.

| **World Framework 1.2** | **World Notebook 1.0** |
| --- | --- |
| ![World Framework provides the entry count for World Notebook and the player reference for the C++ journal](art/framework-1.2.png) | ![The World Notebook page shows two recorded visits toward a goal of five](art/world-notebook-1.0.png) |
| Windows x64 example that shares a world entry count and player reference with other mods. | Luau example with a journal name, a visit counter and an adjustable progress bar. Requires World Framework. |

| **Combat Journal (C++) 1.0** | **Luau Combat Journal 1.0** |
| --- | --- |
| ![C++ journal output from a test save with one visit and a player health value of 70](art/journal-1.0.png) | ![Luau journal output records a game load, one world visit and the player cell](art/combat-journal-1.0.png) |
| Windows x64 example that logs world entries and damage events. Requires World Framework. | Standalone Luau example that saves a visit count and logs actor health and location. |

Open **Logs** to compare the journals. The panels above show data from the same test save. Each journal tracks its own visits.

[Download the four SDK examples](https://github.com/EchoEclipseWolf/viblivion-mods/releases/tag/examples-2026-12-14)

## Carry capacity and navigation

| Strength Carry Capacity 1.0 | Path Grid Viewer 1.1 |
| --- | --- |
| ![Strength multiplier set to 10× in the Mods tab](art/strength-1.0.png) | ![Red and blue path points connected by yellow lines along an Anvil street](art/grid-1.1.png) |
| Adjust how much you can carry per point of Strength. Set the multiplier from **1× to 20×** in F11. The default is **10×**. Feather and Burden keep their usual effects. | Press **F7** to reveal the routes NPCs can follow. Blue points mark preferred routes. Yellow lines show which points connect. |

[Download Strength Carry Capacity and Path Grid Viewer](https://github.com/EchoEclipseWolf/viblivion-mods/releases/tag/browser-stable)

## Actor and script overlays

| Actor Inspector 1.1 | Script Activity 1.1 |
| --- | --- |
| ![Labels above three NPCs show level, health, magicka, fatigue and current AI package](https://github.com/user-attachments/assets/cd6be7d6-0304-49f1-a1c6-f6d216cdc7d0) | ![The Script Activity panel ranks scripts by execution time during play](https://github.com/user-attachments/assets/98be0f5f-d821-4371-b4d9-163adcedb55b) |
| Press **Alt+F10** to see what nearby NPCs and creatures are doing. Enable **Show attributes** in F11 for a more detailed view. | Press **F10** to see which scripts take the most time. **Ctrl+F10** switches between time and calls per second. **Shift+F10** shows the next page. |

### Spell Magicka Discount 1.1

Choose a discount from 0% to 100% in **F11 → Mods**. The cost in the Magic menu changes as you play. In this example, the default 50% discount halves the cost of *Summon Zombie*.

| Discount off · 46 magicka | 50% discount · 23 magicka |
| --- | --- |
| ![Summon Zombie costs 46 magicka at full price](https://github.com/user-attachments/assets/e06b071d-6b2e-4675-984e-18362ebc2f1c) | ![The same spell costs 23 magicka with the discount enabled](https://github.com/user-attachments/assets/2a682d99-7643-4b99-a6dd-3c467ad1707f) |

*These examples of the overlays and spell costs were captured with the [original Windows builds](https://github.com/EchoEclipseWolf/viblivion-mods/releases/tag/native-mods-1.0).*

[Download Actor Inspector, Script Activity and Spell Magicka Discount](https://github.com/EchoEclipseWolf/viblivion-mods/releases/tag/luau-mods-1.1)

## Tutorials

[**Browse all tutorials**](tutorials/README.md) · [Troubleshoot a reload or undo an edit](tutorials/troubleshoot-models.md)

Edit a model while Viblivion stays open. Save the NIF, select your mod in **F11 → Mods**, click the circular arrow once and close F11 to see the change.

| [1 · Set up a model workshop](tutorials/model-workshop.md) | [2 · Swap a vase for flowers](tutorials/swap-a-model.md) | [3 · Edit the shape live](tutorials/edit-a-model-live.md) |
| --- | --- | --- |
| ![The original ceramic vase](art/tutorials/vase-before-swap.png) | ![The same object now appears as a pot of flowers](art/tutorials/vase-flowers.png) | ![The ceramic vase with a wider body and lip](art/tutorials/vase-wide.png) |

## Development feed

In **F11 → Mods → Online mods → Repositories**, choose **Add GitHub repository** and enter `EchoEclipseWolf/viblivion-mods#dev`. You can leave the community catalog enabled.

### Path Edge Probe 1.0

Use **F7** in Path Grid Viewer to see the grid. Press **F8** to cut the nearest two-way connection in your current cell. Press **F8** again in the same cell to restore it. Watch the horizontal yellow line between the two front points.

| Connection cut | Connection restored |
| --- | --- |
| ![Two front points with no line between them](art/edge-cut-1.0.png) | ![The yellow line returns between the two front points](art/edge-restored-1.0.png) |

[Download Path Edge Probe](https://github.com/EchoEclipseWolf/viblivion-mods/releases/download/browser-stable/path-edge-probe-1.0.zip) · The ZIP is in the stable release, while the listing is on `dev`.

### Strength Carry Capacity 0.9 preview

The [development preview](https://github.com/EchoEclipseWolf/viblivion-mods/releases/tag/browser-preview) labels the control **Strength multiplier (preview)**. Its lower version is deliberate so you can test switching sources. Select **Use this source** on the `#dev` listing to try it, then choose `#main` to return to 1.0. [See the stable control](art/strength-1.0.png).
