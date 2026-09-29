# Troubleshooting and FAQ

The plugin's **status strip** (bottom of the window) and its **message history** (clock button) usually say what
went wrong and what to do. Hover a message to read all of it. If that doesn't help, look for your problem below.

## Blender

### The toolbar says Blender: Offline

- Is Blender running, with the **XIV Instant Edit** add-on enabled? Check **Edit > Preferences > Add-ons**.
- Look at the **link icon** in the add-on's **Instant Edit** panel header. If Blender isn't listening, another
  program (often a second Blender) is using port 42424. Close it: Blender retries every few seconds.
- If you changed the port in the add-on's preferences, change **Blender port** in the plugin's
  [Settings > Advanced](Settings#advanced) to match.

### The toolbar says Blender: Mismatch

The add-on and the plugin are different versions. They must match. In the plugin, open
**Settings > Editors** and press **Update add-on** (close Blender first), or update it in Blender's
**Get Extensions**. Blender's own updater sometimes misses updates.

### Quick Export refuses to export

The export panel lists the reasons and names the meshes. The common ones:

- **Not triangulated**: add a Triangulate modifier, or triangulate the mesh.
- **Vertices without bone weights**: weight them. Vertex groups that aren't bones don't count.
- **Racial scaling**: the model was imported reshaped for another race, which is preview-only. Re-import with
  racial scaling off (see [Racial scaling](Racial-Scaling)).
- **Export Without Mashup?**: meshes from several mods are visible. Pick **Create Mashup...** as the target, or
  hide the Contexts you don't want in this export.

### I exported, but nothing changed in game

- Is your character actually wearing that model, in that mod option? Check the **On Screen** tab.
- Models imported from the **Mod Browser** can be ambiguous when a mod uses the same model in several options.
  Import from **On Screen** to be sure you edit what your character uses.
- Check the status strip for a warning.

### I deleted or renamed an `Instant Edit [...]` collection

That model's Context is gone, so Quick Export no longer knows where it came from. Send the model from the game
again and copy your edited meshes into the new collection.

## Textures

### I saved, but the game didn't update

- Did you save over **the same TGA file** that was opened, not a copy somewhere else?
- Was it a **flattened, 32-bit TGA with alpha**? Use the Save Flattened TGA scripts (see
  [Editing textures](Editing-Textures#saving-the-right-way)).
- Is the session **Paused** in the **Sessions** tab? Press play, or the retry button.
- Sessions pause when the game or plugin restarts. Open the texture again to resume.
- For compressed textures, width and height must be divisible by 4.

### My edit looks blocky or smudged in game

That's the texture's original compression. Turn off **Recompress saved textures** in the toolbar's options
(sliders) to save uncompressed.

### The texture editor doesn't open

Set the editor in **Settings > Editors > Texture editor**.

## Substance Painter

### The Painter status dot is off or says Mismatch

- Enable the plugin in Painter: **Python > xiv_instant_edit**.
- After updating Instant Edit, press **Update Painter plugin** in Settings, then restart Painter.

### The paint roller button is missing

Turn on **Paint textures in Substance Painter** in **Settings > Editors**. The button only appears in **On Screen**.

## Animations

### My animation isn't listed

Play it outside combat: an emote, your idle, or walking. It appears under **Playing now**.

### "No compatible source skeleton" / the skeleton isn't found

The skeleton library doesn't know your skeleton mods yet. Press **Rebuild skeleton library** in
[Settings > Cache](Settings#cache). Do this every time you install, update or remove a skeleton mod.

### An edit was interrupted

The **Recent edits** tab shows a count. Open it and undo the interrupted edit to restore its files.

## Setup

### Setup doesn't find my Blender, editor or Painter

- For a Blender unpacked from a ZIP, use **Add a Blender that isn't listed** in **Settings > Editors**.
- Microsoft Store versions, and native Linux programs next to a Wine install of the game, can't be found. Set them
  up by hand: see [Installation and setup](Installation-and-Setup#programs-setup-cant-find).

## Reporting a bug

Please [open an issue on GitHub](https://github.com/link-0402/XIV-Instant-Edit/issues) with:

- The plugin and Blender add-on versions (they must match), and your Blender version.
- What you did, what you expected, and what happened, with the message from the status strip.
- Screenshots if you can.
- For Blender problems, the files in the diagnostics folder (Blender **Tools** panel, diagnostics folder button).
