The **Mod Browser** shows every mod in your Penumbra library. Open one to see what it's made of, change its files
and send them to your editors, whether you're wearing it or not.

<!-- SCREENSHOT: images/plugin/mod-browser.png | The Mod Browser tab: the Build, Import and Open folder tiles, Recent, and the mod tiles -->

## The library

- Click a tile to open the mod in its own window. Hover it to see what the mod changes.
- **Search in** picks what to search: name, author, tag, folder, or what the mod changes (item, emote, face, hair,
  idle).
- **Show** filters by **Active**, **Disabled**, **Not enabled anywhere** or **Duplicates**.
- **Import a mod package** installs a `.pmp` or `.ttmp`. **Build a new mod** opens the
  [build window](Building-a-New-Mod).

## A mod window

<!-- SCREENSHOT: images/plugin/mod-window.png | A mod window: contents on the left, a model's tree in the middle, the inspector on the right -->

- **Left**: lists the mod's items and files, grouped **By option** or **By item**. Files no item uses appear under
  **Other files**.
- **Middle**: holds **Overview**, **Set-up** (an item's models, materials and textures), **Add from game** and **Check**.
- **Right**: shows details of what you picked. Select the mod itself to edit its name, author, version, website,
  description and tags.

To change the mod:

- Drop a file on a tile to replace it. It is copied into the mod, and the original goes to the mod's backups.
- Drop files on an option, or use **Add files**, to add them. Their game paths are filled in from the group's other
  options, and the arrow beside a path lists them.
- Create, rename and remove groups and options. Right-click one to move it up or down.
- Drag an option, or a file with what it uses, onto another option, the default files or a group's option of the
  same name to move it there. An option or group left empty is removed.
- Drag a group onto another group to merge them: options of the same name become one.
- Drag an item onto an option to put it there. You can also drop gear from **Add from game** onto an option.
- Right-click a file, option or group to **Copy** it, then paste it into any open mod. You can use **Move to** on a
  pasted group to move it to that mod's item.
- **Pencil** and **brush** send files to Blender or your image editor, like On Screen. An item's tiles in
  **Set-up** have them too.

Changes are written straight into the mod. Only what you change is touched.

## Check

**Check** finds problems with missing files, variants, races and leftovers, and offers fixes. Nothing changes until you press
**Apply**. **Clean up** shrinks textures, moves files and removes duplicates. Every fix is backed up
([how long](Backups-and-Undo)), and **Restore** puts it back.
