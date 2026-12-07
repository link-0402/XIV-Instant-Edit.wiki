The **Mod Browser** shows every mod in your Penumbra library. Open one to see what it's made of, change its files
and send them to your editors, whether you're wearing it or not.

<!-- SCREENSHOT: images/plugin/mod-browser.png | The Mod Browser tab: the Build, Import and Open folder tiles, Recent, and the mod tiles -->

## The library

- Click a tile to open the mod in its own window. Hover it to see what the mod changes.
- **Search in** picks what to search: name, author, tag, folder, or what the mod changes (item, emote, face, hair,
  idle).
- **Show** filters **Active**, **Disabled**, **Not enabled anywhere** or **Duplicates**.
- **Import a mod package** installs a `.pmp` or `.ttmp`. **Build a new mod** opens the
  [build window](Building-a-New-Mod).

## A mod window

<!-- SCREENSHOT: images/plugin/mod-window.png | A mod window: contents on the left, a model's tree in the middle, the inspector on the right -->

- **Left**: the mod's items and files, **By option** or **By item**. Files no item uses are under **Other files**.
- **Middle**: **Overview**, **Set-up** (an item's models, materials and textures), **Add from game** and **Check**.
- **Right**: details of what you picked. Pick the mod to edit its name, author, version, website, description and
  tags.

To change the mod:

- Drop a file on a tile to replace it. It is copied into the mod, and the original goes to the mod's backups.
- Drop files on an option, or use **Add files**, to add them. Their game paths are filled in from the group's other
  options, and the arrow beside a path lists them.
- Make, rename and remove groups and options. Right-click one to move it up or down.
- Drag an option, or a file with what it uses, onto another option, the default files or a group's option of the
  same name to move it there. An option or group left empty is removed.
- Drag a group onto another group to merge them: options of the same name become one.
- Drag an item onto an option to put it there. Gear from **Add from game** can be dropped on an option too.
- Right-click a file, option or group to **Copy** it, then paste it into any open mod. A pasted group can
  **Move to** that mod's item.
- **Pencil** and **brush** send files to Blender or your image editor, like On Screen. An item's tiles in
  **Set-up** have them too.

Changes are written straight into the mod. Only what you change is touched.

## Check

**Check** finds problems (missing files, variants, races, leftovers) and offers fixes. Nothing changes until you
press **Apply**. **Clean up** shrinks textures, moves files and removes duplicates. Every fix is backed up ([how long](Backups-and-Undo));
**Restore** puts it back.
