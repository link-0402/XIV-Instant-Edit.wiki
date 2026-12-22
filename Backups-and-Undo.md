The **History** tab in the plugin window lists every save over a mod's files. Open a row and press **Undo**.

| Edit | How to go back |
|---|---|
| Models | Blender's **Backups** panel: **Import** or **Restore** |
| Textures and Painter | **History** tab: the clock restores the previous version, and **Restore this version** restores any older one |
| Animations and timelines | **Undo last save**, or **Undo** in the **History** tab |
| Mod Browser fixes and clean-ups | **Undo** in the **History** tab |
| Options, groups and files removed in a mod window | **Undo** in the **History** tab |
| Build window set-ups | **Undo** (Ctrl+Z) and **Redo** (Ctrl+Y) in its toolbar, until the plugin unloads |
| Item effects, face asymmetry, physics saves | **Undo** in the **History** tab |
| Skin seams | **Discard preview**, or **Undo** in the **History** tab after applying |
| Optimise textures | **Restore originals** on its card |
| Heels offset | **Undo** on its card |
| Add body parts | **Undo** on its card, or in the **History** tab |
| Body physics | Turn the saved mod off in Penumbra, or **Stop preview** while previewing |

Backups and edits are kept for 7 days. You can change this up to 90 days with **Keep for** in
[Settings](Settings) > **Cache**. To keep a model backup for good, import it and save the .blend.

<img src="images/blender/panels.png" alt="The Backups panel, among the other panels" width="400">

## The History tab

<img src="images/plugin/history.png" alt="The History tab with saves under Today and one row opened" width="750">

1. Type in **Search mods or files**, or pick a kind: **All changes**, **Textures**, **Materials**, **Animations**,
   **Models** or **Fixes**.
2. Saves are grouped under **Today**, **Yesterday** and **Earlier**.
3. Click a row to see its files.
4. Press **Undo**. **Open mod folder** shows the files in Explorer.

| On a row | What it means |
|---|---|
| **Undone** | Already undone, with the time |
| **Backup expired** | Older than **Keep for**, so it can't be undone |
| **Edit again** | Opens the animation in the Timeline with its layers, cuts and length |
| Warning badge | An animation edit that didn't finish. **Undo** restores its files |

## Good to know

- If a later save changed the same file, Undo asks to undo both, newest first.
- If a file changed outside Instant Edit, Undo asks before overwriting it. A copy of the current file is kept.
- Edits that didn't finish are listed first in their day.
- Open texture edits and Painter projects sit above the list, under **Open sessions**. **Clean up all sessions**
  discards every one: [Editing textures](Editing-Textures).
