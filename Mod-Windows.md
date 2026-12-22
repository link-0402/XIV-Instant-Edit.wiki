Each mod opens in a window of its own from a tile in the [Mod Browser](The-Mod-Browser). Changes are written straight
into the mod. Only what you change is touched.

<!-- SCREENSHOT: images/plugin/mod-window.png | A mod window: contents on the left, a model's tree in the middle, the inspector on the right -->

- **Left**: lists the mod's items and files, grouped **By option** or **By item**. Files no item uses appear under
  **Other files**.
- **Middle**: holds **Overview**, **Set-up** (models, materials and textures as nodes joined by wires), **Add from game**
  and **Check**. **Files** shows every file in the mod, unused files first. Hold **Ctrl** and turn the mouse wheel to zoom
  the nodes, or set **Node size** in Settings.
- **Right**: shows details of what you picked. Select the mod itself to edit its name, author, version, website,
  description and tags.

## Change files

- Drop a file on a node to replace it. It is copied into the mod, and the original goes to the mod's backups.
- A node whose file lives in another option names that option. **Make unique** gives this option its own copy, and
  **Go to** opens the other one.
- Select an option to see what it changes in the items. Parts it leaves alone are dimmed: drop a file on one, or
  right-click it and pick **Change in this option**, to give the option its own. **Files** marks the option's files.
- **Whole chain** also shows the files an option only uses. Untick it to see just the option's own files.
- Drag a wire from a model's material slot onto a material, or from a material's texture slot onto a texture, to use
  that one.
- Drop files on an option, or use **Add files**, to add them. Their game paths are filled in from the group's other
  options, or else from the mod's other files, and the arrow beside a path lists them.
- **Add files** puts every file in one place, makes each file an option of its own (**New option each**), or lets you
  **Choose per file**.
- Select a file to see its game path, what it uses and what uses it. **Used in options** ticks the options that carry it.
- **Pencil** and **brush** send files to Blender or your image editor, like On Screen. An item's nodes in
  **Set-up** have them too. A file's menu also has **Open in Material editor**, **Send this animation to Blender** and
  **Edit the item's effect and sound** ([Item effects](Item-Effects)).

## Groups and options

- **New group** makes a group. With **single**, players pick one option; with **multiple**, any number, up to 32.
  Select a group to change this under **Selection type**. Two more kinds have options without files of their own:
  - **combining**: every combination of its options, up to 8, has its own files. Select a combination to add them.
  - **IMC attributes**: each option shows or hides parts (A to J) of one item. A part belongs to one option.
     **Use the item's look** brings back the item's materials and effect when the group hides them.
- Create, rename and remove groups and options. Select one to set its description, priority and default picks.
- A **Parts** group comes from a model's part tags. Select it to name it and its parts, choose which start on, or
  add or remove it.
- Select an option or **Default files** to add, change or remove its file swaps and metadata entries.
- Drag an option between others to change the order. Ctrl or Shift click picks several.
- **F2** renames, **Del** removes, and **Ctrl+C**, **Ctrl+X**, **Ctrl+V** and **Ctrl+D** copy, cut, paste and duplicate.
- Drag an option, or a file with what it uses, onto another option, the default files or a group's option of the
  same name to move it there. An option or group left empty is removed.
- Drag a group onto another group to merge them: options of the same name become one.
- Drag an item onto an option to put it there. You can also drop gear from **Add from game** onto an option.
- Right-click a file, option or group to **Copy** it, then paste it into any open mod. You can use **Move to** on a
  pasted group to move it to that mod's item.
- **Copy with referenced files** copies a file with the files it uses, such as a model's materials and textures.

## The status bar

The bar at the bottom says whether the mod is up to date.

| It says | Meaning |
|---|---|
| **Changes waiting** | Your changes are saved shortly after you stop editing |
| **Mod up to date** | Everything is in the mod |
| **N changed elsewhere** | Files were also changed elsewhere, such as in Penumbra. Click it to pick **Use setup here** or **Keep external change** for each. |
| **Update failed** | Click it for details and **Try again** |

**Redraw your character** redraws you, your mount, minion and summons. **Reload in Penumbra** reloads the mod there.

## Good to know

- **Undo** (Ctrl+Z) takes back your last change in this window, and **Redo** (Ctrl+Y) brings it back while the window is
  open. Older ones are in the **History** tab.
- The **⋮** menu at the top right has **Enabled**, **Duplicate mod**, **Export as .pmp**, **Delete mod** and more.
  **Duplicate mod** copies the mod to "Name (copy)" and opens the copy. **Delete mod** moves it to the Recycle Bin.
- **Check** finds and fixes problems: [Checking and cleaning up a mod](Checking-and-Cleaning-Up-a-Mod).
- **File Stash** at the top right opens the [File Stash](The-File-Stash).
- Renaming a group can reset its picks in your collections.
- A mod made elsewhere gets its `meta.json` backed up before the first change.
