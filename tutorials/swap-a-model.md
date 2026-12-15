# 2 · Swap a model while the game runs

[All tutorials](README.md) · [Previous · Set up the workshop](model-workshop.md)

Turn an empty vase into a planter, then turn it back. All you need is the [workshop and the two NIF files from the setup guide](model-workshop.md). You can leave your 3D editor closed.

| Before | After one F11 reload |
| --- | --- |
| ![An empty ceramic vase on the floor.](../art/tutorials/vase-before-swap.png) | ![A smaller pot of white and yellow flowers under the same cursor. The label still reads Ceramic Vase.](../art/tutorials/vase-flowers.png) |

## 1. Replace the working copy

1. Leave the vase in view and press **Alt + Tab** to switch to your files.
2. Create an empty temporary folder outside the game. Copy `UpperClassPlanter05.nif` into it so both originals stay safe.
3. In the temporary folder, rename the copy to `UpperVaseCeramic01.nif`. Copy that renamed file into the folder below and replace the workshop’s vase.

```text
native-mods/model-workshop/assets/meshes/Clutter/UpperClass/
```

**The filename matters.** The game asks for the vase by its path. Leaving the copy named `UpperClassPlanter05.nif` would only affect objects that use the planter path.

## 2. Queue one reload

1. Switch back to Viblivion and press **F11**.
2. Open **Mods** and select **Model Workshop** on the left.
3. Click the **circular arrow** once. It’s the first button above the mod name.

| Find the circular arrow | Stop when you see this |
| --- | --- |
| ![The first toolbar button has a gold outline and the hint Reload on close.](../art/tutorials/reload-button.png) | ![The status below Model Workshop now reads Reload on close and the button hint reads Cancel pending reload.](../art/tutorials/reload-queued.png) |

The status changes from green **Active** to **Reload on close**. Clicking the arrow a second time cancels the request.

## 3. Close F11 and look down

Press **F11** again to return to the world. The flowers should now be visible. Point at the planter and the name still reads **Ceramic Vase**. You changed the model on the same object.

If nothing changed, [check the file path and priority](troubleshoot-models.md) before trying another edit.

## 4. Put the empty vase back

Copy the original `UpperVaseCeramic01.nif` from your work folder over the workshop file. Use the circular arrow again, then close F11. The empty vase should reappear, ready for the shape exercise.

**Next** · [Widen the vase and preview each edit](edit-a-model-live.md).
