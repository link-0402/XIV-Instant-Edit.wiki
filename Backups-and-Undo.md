Instant Edit backs up what a save replaces. The **History** tab in the plugin window lists every save over a mod's files.
Open a row and press **Undo**.

<img src="images/plugin/history.png" alt="The History tab with saves under Today and one row opened" width="750">

1. Type in **Search mods or files**, or pick a kind: **All changes**, **Textures**, **Materials**, **Animations**,
   **Models** or **Fixes**.
2. Click a row to see its files.
3. Press **Undo**. **Open mod folder** shows the files in Explorer.

| On a row | What it means |
|---|---|
| **Undone** | Already undone, with the time |
| **Backup expired** | Older than **Keep for**, so it can't be undone |
| **Edit again** | Opens the animation in the Timeline with its layers, cuts and length |
| **Restore this version** | Puts back one of a texture's earlier saves |
| Warning badge | An animation edit that didn't finish. **Undo** restores its files |

## Other ways to undo

| Edit | Where |
|---|---|
| Models | Blender's **Backups** panel: **Import** or **Restore** |
| Model parts | **Undo save** in the Model parts window |
| Textures | The clock on the texture's open session restores the original or an earlier save |
| Materials | **Undo last save** in the Material window's menu |
| Animations | **Undo last save** in the Timeline |
| Physics | **Undo save** in the Physics window. Turn a new physics mod off in Penumbra |
| Changes in a mod window | **Undo** (Ctrl+Z) and **Redo** (Ctrl+Y) in the window, for changes since you opened it |
| Build window | **Undo** (Ctrl+Z) and **Redo** (Ctrl+Y), until the plugin unloads |
| Skin seams, face asymmetry | **Discard preview**, before you apply |
| Optimise textures | **Restore originals** on its card |
| Heels offset, Add body parts | **Undo** on the card |
| Head tracking | **Game default** on its card, then **Save** |

<img src="images/blender/panels.png" alt="The Backups panel, among the other panels" width="400">

## Good to know

- Backups and edits are kept for 7 days. You can change this up to 90 days with **Keep for** in
  [Settings](Settings) > **Cache**. To keep a model backup for good, import it and save the .blend.
- If a later save changed the same file, Undo asks to undo both, newest first.
- If a file changed outside Instant Edit, Undo asks before overwriting it. A copy of the current file is kept.
- Edits that didn't finish are listed first in their day.
- Painter projects and open texture edits sit above the list: [Editing textures](Editing-Textures#sessions).
