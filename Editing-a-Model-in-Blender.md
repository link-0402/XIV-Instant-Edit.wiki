![A sweater and jeans sent from the game to Blender](images/blender/overview.png)

1. Start Blender, press **N** and open the **IE - Instant Edit** tab.
2. In game, press the **pencil** on a model in **On Screen**, a [mod window](The-Mod-Browser) or
   [Game Files](Game-Files).
3. Edit it in Blender.
4. Press **Quick Export**. The mod is updated and your character redrawn.

<img src="images/blender/instant-edit-panel.png" alt="The Instant Edit panel with Quick Export" width="450">

The model arrives in an `Instant Edit [...]` collection that remembers where it came from. Don't rename, move or
delete it before you export.

## Rules

- Meshes must be triangulated. A Triangulate modifier is fine.
- Every vertex needs a bone weight.
- Mesh names set the group and part, like `2.1 Collar`.

The panel lists anything that breaks these, with the meshes to fix.

## Good to know

- Import options are under the **sliders** in the plugin: preview materials, using your own armature, and
  [racial scaling](Racial-Scaling).
- You can send several models into one scene. The radio button picks which one Quick Export writes.
- The gear next to Quick Export picks which **Parts** to export, sets a **Shortcut** and can
  **Create Penumbra Attribute Group**.
- To save somewhere other than the original file, see [Export targets](Export-Targets-Options-Mods-and-Mashups).
- Hair weighted with Magic Fit's **Hair Weights** sets the hair's skeleton (EST entry) when exported.
- Heels: give a part the attribute `heels_offset=0.15`, or turn on **Options > Export > Calculate Heels Offset**.
