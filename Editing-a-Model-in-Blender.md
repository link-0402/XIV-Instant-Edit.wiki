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

- Meshes must be triangulated. An active Triangulate modifier also works and is applied on export.
- Every vertex needs to be weighted to at least one bone of its armature. A mesh without an armature gets the
  model's armature on export.
- Export applies each mesh's location, rotation and scale.
- Mesh names set the group and part, like `2.1 Collar`.

The panel lists anything that breaks these rules, with the meshes to fix. Quick Export refuses when there are readiness
errors and says what to fix.

## Good to know

- Import options are under the **sliders** in the plugin: preview materials, using your own armature, and
  [racial scaling](Racial-Scaling).
- The plugin window's status says **Imported** once Blender has the model, and names parts Blender couldn't read.
- You can send several models into one scene. The radio button picks which one Quick Export writes.
- The gear next to Quick Export lets you pick which **Parts** to export, set a **Shortcut** and use
  **Create Penumbra Attribute Group**.
- To save somewhere other than the original file, see [Export targets](Export-Targets-Options-Mods-and-Mashups).
- Hair weighted with [Magic Fit's](https://github.com/link-0402/MagicFit) **Hair Weights** sets the hair's skeleton
  (EST entry) when exported.
- For heels, give a part the attribute `heels_offset=0.15`, or turn on **Options > Export > Calculate Heels Offset**.
  You can also use **Heels offset** in [Quick Actions](Quick-Actions) afterwards for any model you wear that sets your
  height.
