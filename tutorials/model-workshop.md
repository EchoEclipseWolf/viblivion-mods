# 1 · Set up a model workshop

[All tutorials](README.md) · [Mod list](../README.md)

Make a local F11 mod called **Model Workshop**. It gives you a place to save your edits while the game keeps running. This example uses a ceramic vase from your own copy of Oblivion.

You’ll need **Viblivion for Windows x64**, a plain text editor and a way to open a BSA game archive, such as [BSA Browser](https://github.com/AlexxEG/BSA_Browser). You can do the first two tutorials without a 3D editor.

## 1. Create a folder beside the game

1. Open the folder that contains `Oblivion.exe`.
2. Open `native-mods` or create it if it’s missing.
3. Inside it, create `model-workshop`. Keep this folder open.

## 2. Tell F11 about the mod

Save the following as `mod.ini` inside `model-workshop`. In Notepad, choose **Save as type → All files** so you don’t end up with `mod.ini.txt`.

```ini
id = local.model-workshop
name = Model Workshop
version = 1.0
type = assets
description = Preview your model edits without leaving the game.
```

The line `type = assets` lets the game load the files in this folder without a script or a DLL.

## 3. Make a working copy of the vase

1. In your archive browser, open `Data/Oblivion - Meshes.bsa`.
2. Search for `UpperVaseCeramic01.nif`. A NIF is a model file. If you plan to try the flower swap, also find `UpperClassPlanter05.nif` in the same folder.
3. Extract the files to a separate work folder outside the game. Keep these originals for later.
4. Inside `model-workshop`, create the folders shown below. Copy **only the vase** into `UpperClass`.

```text
Oblivion.exe
native-mods/
└── model-workshop/
    ├── mod.ini
    └── assets/
        └── meshes/
            └── Clutter/
                └── UpperClass/
                    └── UpperVaseCeramic01.nif
```

**For your own model**, match the path the game loads under `Data`. A file at `Data/meshes/Clutter/Example.nif` goes at `model-workshop/assets/meshes/Clutter/Example.nif`. Watch for an extra `Data` or a second `meshes` folder when extracting.

## 4. Check the Mods tab

1. Launch Viblivion and load a test save. If the game was open when you created the new mod folder, relaunch once so it can find `mod.ini`.
2. Press **F11 → Mods**. Select **Model Workshop** in the installed list. Look for the green **Active** label. If it’s disabled, use the triangular **Enable now** button.
3. Check **Asset priority** at the bottom of the list. For this exercise, choose **Prefer F11 mods**. This setting affects all saves, so remember your previous choice.
4. Press **F11** to return to the game. The vase still looks ordinary because the working copy matches the original.

![The Mods tab shows Model Workshop as Active and Asset priority set to Prefer F11 mods.](../art/tutorials/model-workshop.png)

## 5. Put a vase in view

On a test save, stand on a flat floor with some clear space in front of you. Open the console with the key below **Esc** on a US keyboard, enter this command once, then press **Enter** and close the console with the same key.

```text
player.placeatme 00025081 1 85 0
```

Look down. You should see **Ceramic Vase** when you point at it. Leave it on the floor for the next steps. The command adds an object to the world, so exit without saving if you don’t want to keep it.

![A plain ceramic vase on the floor with the Ceramic Vase name visible in the lower right.](../art/tutorials/vase-original.png)

**Next** · [Swap the vase for flowers](swap-a-model.md) or [start editing its shape](edit-a-model-live.md).
