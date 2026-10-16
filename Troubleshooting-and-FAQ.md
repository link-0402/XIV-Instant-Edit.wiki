The status strip at the bottom of the plugin window usually says what went wrong. Hover it to read all of it.

## Blender

- **Offline**: start Blender and enable the add-on. If another program (often a second Blender) uses port 42424,
  close it.
- **Mismatch**: **Settings > Editors > Update add-on**, with Blender closed.
- **Quick Export refuses**: the panel names the meshes. Usually: triangulate, add bone weights, or pick
  **Save as c0801 Model** for reshaped gear.
- **Nothing changed in game**: check in **On Screen** that you wear that model in that option.
- **Deleted an `Instant Edit [...]` collection**: send the model again and copy your meshes into the new one.

## Textures

- **The game didn't update**: save over the same TGA, flattened, 32-bit with alpha. Check the session isn't paused.
- **Blocky edit**: turn off **Recompress saved textures** (sliders).
- **Painter dot off**: enable **Python > xiv_instant_edit** in Painter. After updates, press
  **Update Painter plugin** and restart Painter.

## Animations

- **Not listed**: play it outside combat.
- **Skeleton not found**: **Rebuild skeleton library** in **Settings > Cache**.
- **An edit was interrupted**: undo it in the Timeline window's **Edits** tab.

## Reporting a bug

[Open an issue](https://github.com/link-0402/XIV-Instant-Edit/issues) with the plugin and add-on versions, what
you did, and the status strip message. For Blender problems, add the files from the diagnostics folder
(**Tools** panel).
