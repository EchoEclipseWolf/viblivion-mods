# Viblivion Mods

Change how much you can carry, spend less magicka, or see what NPCs and scripts are doing while you play.

**[Browse releases](https://github.com/EchoEclipseWolf/viblivion-mods/releases)** · [Community catalog](https://echoeclipsewolf.github.io/viblivion-mods/catalog.json) · [Development feed](#development-feed)

## Install or update

1. In Viblivion, open **F11 → Mods → Online mods** and select a mod.
2. Choose **Install** or **Update**. Return to **Mods** to enable it and adjust its settings.
3. If an update is missing, open **Repositories → Refresh catalog**.

For a manual install, download the individual mod ZIP from its release. Extract it into its own folder under `native-mods` beside the game executable. For example, the manifest for Actor Inspector belongs at `native-mods/actor-inspector/mod.ini`.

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
