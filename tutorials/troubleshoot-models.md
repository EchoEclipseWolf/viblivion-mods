# 4 · Check a missing edit and restore the original

[All tutorials](README.md) · [Previous · Edit a model live](edit-a-model-live.md)

If you’ve closed F11 and the object still looks the same, start with the first check that matches what you see.

## The mod is missing or disabled

1. Check that `native-mods/model-workshop/mod.ini` sits beside the `assets` folder. Look for a hidden `.txt` extension or a second `model-workshop` folder inside the first.
2. If you created the mod while the game was running, relaunch once to discover the new folder. Later edits to files inside an active art pack use **Reload on close**.
3. If the mod is listed as **Disabled**, select it, click the triangular **Enable now** button and close F11.

## The mod is active but nothing changed

1. **Check the file.** Reopen the NIF from the workshop folder in your editor. If you still see the old shape there, save or export the edited NIF to [the exact workshop path](model-workshop.md). Use real files and folders. Viblivion skips symlinks and junctions.
2. **Check which copy wins.** In **F11 → Mods → Asset priority**, choose **Prefer F11 mods** for this test. With **Prefer game assets**, an existing loose file or archive copy takes priority. This choice applies across saves.
3. **Check other mods.** If two active packages supply the same path, the alphabetically first `id` in their manifests wins. Another plugin can also point the object to a different NIF. Try the [plain vase exercise](swap-a-model.md) to isolate the problem.
4. **Check the reload.** Select the workshop, click the circular arrow once and close F11. Reopen **Mods → Model Workshop** and select the third button, **Package logs**. Look for `reloaded`. This confirms the pack reloaded. The file path and priority still decide which model appears.

![Model Workshop logs show reloaded as the newest entry above the activation messages.](../art/tutorials/workshop-reloaded.png)

If the object changed shape but has a gap, [check the individual pieces](edit-a-model-live.md#inspect-and-refine). Repeating the reload will draw the same saved geometry.

## The vase works but another model doesn’t

On Windows x64, start with a nearby static object or a miscellaneous item already visible in the world. These are the easiest models to test.

| Model | What to try |
| --- | --- |
| Placed static or miscellaneous object | Check the loaded object up close. Another use of the same model can keep an older copy in memory. If needed, revisit the area after it unloads. |
| Equipped clothing | Check the mesh for the view you’re testing. First-person, third-person and dropped items can use different files. |
| NPC or creature skeleton | Try a standing, idle actor outside combat or interactions. The player’s own skeleton does not use this live refresh. |

A fresh game launch may still be necessary for a model that stays cached. The [vase test](model-workshop.md) lets you verify your setup separately.

## Compare with the original or undo an edit

1. In **F11 → Mods → Model Workshop**, click the middle **pause** button for **Disable now**. Close F11 to see the next available copy. With no competing replacer, you’ll see the original vase.
2. To preview your work again, click the **play** button for **Enable now** and close F11. Both actions leave the files on disk.
3. To discard just the vase edit, copy your untouched NIF back into the workshop, enable the pack and use **Reload on close**. Restore your previous **Asset priority** setting when you finish.

| Temporarily turn the workshop off | Turn it back on |
| --- | --- |
| ![The middle pause button is highlighted and labeled Disable now on an active workshop.](../art/tutorials/disable-workshop.png) | ![The middle button has become a play triangle labeled Enable now on the disabled workshop.](../art/tutorials/enable-workshop.png) |

[Back to all tutorials](README.md) · [Browse the mod list](../README.md)
