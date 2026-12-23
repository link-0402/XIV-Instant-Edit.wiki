![A sweater and jeans sent from the game to Blender](images/blender/overview.png)

1. Start Blender, press **N** and open the **IE - Instant Edit** tab.
2. In game, press the **pencil** on a model in [On Screen](On-Screen), a [mod window](Mod-Windows) or
   [Game Files](Game-Files).
3. Edit it in Blender.
4. Press **Quick Export**. The mod is updated and your character redrawn. For one of the game's own models, the button
   reads **Create Penumbra Mod...** and asks for a name.

<img src="images/blender/instant-edit-panel.png" alt="The Instant Edit panel with Quick Export" width="450">

The model arrives in its own collection, named after its mod. It remembers where it came from, so don't delete it before
you export.

## Rules

- Meshes must be triangulated. An active Triangulate modifier also works and is applied on export.
- Every vertex needs to be weighted to at least one bone of its armature. A mesh without an armature gets the
  model's armature on export.
- Export applies each mesh's location, rotation and scale.
- Mesh names set the group and part, like `2.1 Collar`.
- Shape keys are left out unless you tick **Options > Export > Keep Shape Keys**.

The panel lists anything that stops the export, with the meshes to fix.

## Good to know

- Import options are under the **sliders** in the plugin:
  [Import and export options](The-Plugin-Window#import-and-export-options).
- The plugin window's status says **Imported** once Blender has the model, and names parts Blender couldn't read.
- You can send several models into one scene. The radio button picks which one Quick Export writes.
- To save somewhere other than the original file, or export only some parts, see
  [Export targets](Export-Targets-Options-Mods-and-Mashups).
- The other panels and tools: [The Blender add-on](The-Blender-Add-on).
- Hair weighted with [Magic Fit's](https://github.com/link-0402/MagicFit) **Hair Weights** sets the hair's skeleton
  when exported: [Hair physics](Hair-Physics).
- For heels, give a part the attribute `heels_offset=0.15`, or turn on **Options > Export > Calculate Heels Offset**.
  You can also use [Heels offset](Heels-Offset) afterwards for any model you wear that sets your height.
