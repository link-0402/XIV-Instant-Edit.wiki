The status strip at the bottom of the plugin window usually says what went wrong. Hover it to read all of it.

## Blender

- **Offline**: start Blender and enable the add-on. If another program, often a second Blender window, uses port 42424,
  close it.
- **Mismatch**: close Blender and use **Settings > Editors > Update add-on**.
- **Quick Export refuses**: the panel names the meshes to fix. Usually you need to triangulate, add bone weights, or
  pick **Save as c0801 Model** for reshaped gear.
- **Waiting**: Blender asks whether to replace your last character send. Answer it in Blender's window.
- **Nothing changed in game**: check in **On Screen** that your character wears that model in that option.
- **Deleted an `Instant Edit [...]` collection**: send the model again and copy your meshes into the new one.

## Textures

- **The game didn't update**: save over the same TGA as a flattened 32-bit file with alpha, and check that the
  session isn't paused.
- **Blocky edit**: the texture was compressed and the compression changed how it looks. Try replacing the texture with an uncompressed copy.
- **Painter dot off**: enable **Python > xiv_instant_edit** in Painter. After updates, press
  **Update Painter plugin** and restart Painter.

## Animations

- **Not listed**: play the animation outside combat.
- **Skeleton not found**: turn on **Read my installed mods** in **Settings > Cache**, then press
  **Rebuild skeleton library**.
- **An edit was interrupted**: undo it in the plugin window's **History** tab.
- **A sound link or .mp3 won't load**: press **Download** under **Sound tools** in **Settings > Editors**.

## Mods

- **A mod looks wrong or breaks something**: open it in the Mod Browser and press **Check mod**:
  [Checking and cleaning up a mod](Checking-and-Cleaning-Up-a-Mod).
- **A package's model isn't in the stash as .mdl**: models from other games come in as .glb. Send them to Blender and
  save them back to the stash: [The File Stash](The-File-Stash#models).
- **A mod window says it changed elsewhere**: pick **Use setup here** or **Keep external**: [Mod windows](Mod-Windows).

## Reporting a bug

Press **Copy report** in **Settings > General**. [Open an issue](https://github.com/link-0402/XIV-Instant-Edit/issues), paste
it, and say what you did. The report has versions, settings and recent errors, not your folders or name. For Blender problems, add the files from the diagnostics folder
(**Tools** panel).
