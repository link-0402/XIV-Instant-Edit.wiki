The status strip at the bottom of the plugin window usually says what went wrong. Hover it to read all of it.

## Setup

- **Penumbra: Unavailable**: install or enable Penumbra, 1.7.1.0 or newer.
- **Your Blender isn't listed**: press **Add Blender manually**, or
  [install the add-on by hand](Installation-and-Setup#installing-the-add-on-by-hand).
- **An add-on won't install or update**: close Blender first.

## Blender

- **Offline**: start Blender and enable the add-on. If another program, often a second Blender window, uses port 42424,
  close it.
- **Mismatch**: the add-on is too old for the plugin. Close Blender and use **Settings > Editors > Update add-on**.
- **Waiting**: Blender asks whether to replace your last character send. Answer it in Blender's window.
- **No exports**: another program uses the listener port. Close it, or change **Listener port** in
  **Settings > Advanced**.
- **Quick Export refuses**: the panel names the meshes to fix. Usually you need to triangulate, add bone weights, or
  pick **Save as c0801 Model** for reshaped gear.
- **Nothing changed in game**: check in **On Screen** that your character wears that model in that option.
- **Shape keys are missing**: tick **Options > Export > Keep Shape Keys** in the add-on.
- **Deleted a model's collection**: send the model again and copy your meshes into the new one.

## Textures

- **The brush doesn't open anything**: pick your editor in **Settings > Editors**.
- **The game didn't update**: save over the same TGA as a flattened 32-bit file with alpha, and check that the
  session isn't paused.
- **Painter dot off**: enable **Python > xiv_instant_edit** in Painter. After updates, press
  **Update Painter plugin** and restart Painter.

## Animations

- **Not listed**: play the animation on foot, outside combat.
- **Skeleton not found**: turn on **Read my installed mods** in **Settings > Cache**, then press
  **Rebuild skeleton library**.
- **An edit was interrupted**: undo it in the plugin window's **History** tab.
- **A sound link or .mp3 won't load**: press **Download** under **Sound tools** in **Settings > Editors**.

## Mods

- **A mod looks wrong or breaks something**: open it in the Mod Browser and press **Check mod**:
  [Checking and cleaning up a mod](Checking-and-Cleaning-Up-a-Mod).
- **A package's model isn't in the stash as .mdl**: Sims models come out as .glb, and Unity models keep their own format.
  Send them to Blender and save them back to the stash: [The File Stash](The-File-Stash#models).
- **A mod window says it changed elsewhere**: pick **Use setup here** or **Keep external change**:
  [Mod windows](Mod-Windows#the-status-bar).

## Reporting a bug

Press **Copy report** in **Settings > General**. [Open an issue](https://github.com/link-0402/XIV-Instant-Edit/issues), paste
it, and say what you did. The report has versions, settings and recent errors, not your folders or name. For Blender problems, add the files from the diagnostics folder
(**Tools** panel).
