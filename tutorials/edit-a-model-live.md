# 3 · Edit a model and see it change in game

[All tutorials](README.md) · [Previous · Swap a model](swap-a-model.md)

Keep the game open, widen a vase in your editor and inspect the result from the same spot. You can repeat this as often as you like on a loaded, supported model.

| Original vase | After widening all three pieces |
| --- | --- |
| ![The original vase has a narrow opening and a tall silhouette.](../art/tutorials/vase-original.png) | ![The same vase is wider at the rim, body and foot, with the inner wall meeting the rim.](../art/tutorials/vase-wide.png) |

**Already have an art pack?** Save or export the finished `.nif` to the matching path inside your pack’s `assets/meshes` folder, then [refresh it in F11](#refresh-in-f11). Saving an editor project alone leaves the in-game file unchanged.

## Open the working copy

1. Complete [the one-time setup](model-workshop.md) and leave the plain vase in view. If you tried the flower swap, restore the original vase first.
2. Press **Alt + Tab** and open the following file in [NifSkope](https://github.com/niftools/nifskope/releases). Keep the untouched original in your separate work folder.

```text
native-mods/model-workshop/assets/meshes/Clutter/UpperClass/UpperVaseCeramic01.nif
```

## Widen the vase

1. Expand the root `NiNode` in the block list. Find the three `NiTriShape` entries listed below. Each holds a different piece of the vase.
2. Right-click the first **NiTriShape** and choose **Transform → Scale Vertices**.
3. Set **X** to `1.6`, **Y** to `1.6` and **Z** to `1.0`. For this shape test, clear **Scale Normals** if shown. Click **Scale**.
4. Repeat the same operation **once** on each of the remaining two shapes. Save the NIF to the same path.

| Shape in the block list | Piece | X | Y | Z |
| --- | --- | ---: | ---: | ---: |
| `UpperVaseCeramic01:0` | Body and rim | 1.6 | 1.6 | 1.0 |
| `UpperVaseCeramic01:1` | Inner wall | 1.6 | 1.6 | 1.0 |
| `UpperVaseCeramic01:2` | Foot | 1.6 | 1.6 | 1.0 |

X and Y control the width and depth. Leaving Z at 1 keeps the height. This is a visual test. The vase’s collision shape still has its original dimensions.

## Refresh in F11

1. Switch back to the game. Press **F11 → Mods** and select **Model Workshop**.
2. Click the **circular arrow** above the mod name once. Wait for the status to read **Reload on close**.
3. **Press F11 to close the menu.** That’s when the game rereads the file and updates the vase.

![Model Workshop has Reload on close in gold beneath its name. The first toolbar button can now cancel the pending reload.](../art/tutorials/reload-queued.png)

## Inspect and refine

Look down through the opening. The inside wall should meet the rim all the way around. In the first test below, the inside was still the original width. A second edit fixed it without restarting the game.

| Missed the inner wall | Scaled the inner wall to match |
| --- | --- |
| ![A gap under the rim reveals the narrow original inner wall and the floor behind it.](../art/tutorials/vase-gap.png) | ![The matching inner wall fills the opening under the rim.](../art/tutorials/vase-wide.png) |

If you missed one piece, scale only that piece and repeat **Save → Reload on close → Close F11**. If you lose track, open a fresh copy of the original and try `1.2` on X and Y for a subtler change. Scaling an already widened piece multiplies the change.

**Next** · [Check a missing edit or switch back to the original](troubleshoot-models.md).
