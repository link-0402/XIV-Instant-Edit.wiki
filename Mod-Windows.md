Each mod opens in a window of its own from a tile in the [Mod Browser](The-Mod-Browser). Changes are written straight
into the mod. Only what you change is touched.

<!-- SCREENSHOT: images/plugin/mod-window.png | A mod window: contents on the left, a model's tree in the middle, the inspector on the right -->

| Part | What's there |
|---|---|
| **Left** | The mod's items and files, grouped **By option** or **By item**. Files no item uses are under **Other files**. |
| **Middle** | **Overview**, **Set-up**, **Add from game** and **Check** |
| **Right** | Details of what you picked. Select the mod itself to edit its name, author, version, website, description and tags. |

**Set-up** shows models, materials and textures as nodes joined by wires. **Files**, the switch above it, lists every file
in the mod instead, unused files first. Hold **Ctrl** and turn the mouse wheel to zoom the nodes.

**Undo** (Ctrl+Z) takes back your last change in this window, and **Redo** (Ctrl+Y) brings it back. Changes from before you
opened the window are in the **History** tab.

## Change files

- Drop a file on a node to replace it. It is copied into the mod, and the original goes to the mod's backups.
- Select a model or texture and press the **pencil** or **brush** on the right to send it to Blender or your image editor.
- A file's menu also has **Open in Material editor**, **Send this animation to Blender** and
  **Edit the item's effect and sound** ([Item effects](Item-Effects)).
- A node whose file lives in another option names that option. **Make unique** gives this option its own copy, and
  **Go to** opens the other one.
- Drag a wire from a model's material slot onto a material, or from a material's texture slot onto a texture, to use
  that one.
- Select a file to see its game path, what it uses and what uses it. **Used in options** ticks the options that carry it.
- **Remove from mod** in a file's menu, or an item's trash button, takes it out. The files are backed up first.

## Add items and files

- **Add from game**: pick where it goes under **Add into**, select an item and press **Add to mod**. You can also drop gear
  onto an option.
- Drop files on an option, or use **Add files**. Their game paths are filled in from the group's other options, or else from
  the mod's other files, and the arrow beside a path lists them.
- **Add files** puts every file in one place, makes each file an option of its own (**New option each**), or lets you
  **Choose per file**.

## Groups and options

**New group** makes a group and asks for its **Selection type**. **Add option** in the group's menu adds an option.

| Type | Players |
|---|---|
| **single** | Pick one option |
| **multiple** | Pick any number of options, up to 32 |
| **combining** | Pick any number, up to 8, and every combination has its own files. Select a combination to add them. |
| **IMC attributes** | Show or hide parts (A to J) of one item. A part belongs to one option. **Use the item's look** brings back the item's materials and effect when the group hides them. |

- Select a group or option to set its description, default picks and priority. A group also has a **Page**, and can switch
  between **single** and **multiple**.
- Select an option to see what it changes in the items. Parts it leaves alone are dimmed: drop a file on one, or
  right-click it and pick **Change in this option**, to give the option its own.
- **Whole chain** also shows the files an option only uses. Untick it to see just the option's own files.
- Select an option or **Default files** to add, change or remove its file swaps and metadata entries.
- A **Parts** group comes from a model's part tags. Select it to name it and its parts, choose which start on, or
  add or remove it.

## Move and copy

- Drag an option between others to change the order. Ctrl or Shift click picks several.
- Drag an option, or a file with what it uses, onto another option or the default files to move it there. An option can
  also go into another group. An option or group left empty is removed.
- Drag a group onto another group to merge them: options of the same name become one.
- Drag an item onto an option to put it there, or right-click it and pick **Goes into**.
- Right-click a file, option or group to **Copy** it, then paste it into any open mod. **Move to** in the paste window moves
  its textures and materials to one of that mod's items.
- **Copy with referenced files** copies a file with the files it uses, such as a model's materials and textures.
- **F2** renames, **Del** removes, and **Ctrl+C**, **Ctrl+X**, **Ctrl+V** and **Ctrl+D** copy, cut, paste and duplicate.

## The status bar

The bar at the bottom says whether the mod is up to date.

| It says | Meaning |
|---|---|
| **Changes waiting** | Your changes are saved shortly after you stop editing |
| **Mod up to date** | Everything is in the mod |
| **N items not saved** | These items have problems. Fix them to save |
| **N changed elsewhere** | Files were also changed elsewhere, such as in Penumbra. Click it to pick **Use setup here** or **Keep external change** for each. |
| **Update failed** | Click it for details and **Try again** |

Click the status for **Redraw your character**, which redraws you, your mount, minion and summons, and
**Reload in Penumbra**.

## Good to know

- The **⋮** menu at the top right has **Enabled**, **Duplicate mod**, **Export as .pmp**, **Delete mod** and more.
  **Duplicate mod** copies the mod to "Name (copy)" and opens the copy. **Delete mod** moves it to the Recycle Bin.
- **Check** finds and fixes problems: [Checking and cleaning up a mod](Checking-and-Cleaning-Up-a-Mod).
- **File Stash** at the top right opens the [File Stash](The-File-Stash).
- Renaming a group can reset its picks in your collections.
- A mod made elsewhere gets its `meta.json` backed up before the first change.
