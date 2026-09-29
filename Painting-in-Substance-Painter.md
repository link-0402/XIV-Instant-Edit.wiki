# Painting in Substance Painter

Paint directly on a 3D model in Adobe Substance 3D Painter, then send the textures back to the game with one
button. Painter gets exactly the materials and textures your character renders right now, including skin and
texture-only mods.

You need Substance 3D Painter 10.0.1 or newer (Adobe or Steam).

## One-time setup

1. In the plugin's [Settings](Settings) (**Editors** tab) or the first-time setup, tick
   **Paint textures in Substance Painter**.
2. Press **Install Painter plugin**. Instant Edit finds Painter and installs its plugin into the folder Painter
   reads plugins from.
3. Start Painter and enable the plugin once: **Python > xiv_instant_edit**.
4. Back in game, the toolbar now shows a **Painter** status dot.

When Settings later shows **Update Painter plugin**, press it and restart Painter.

## Step by step

1. Open **On Screen**. (Painting only works from On Screen, because it uses exactly what your character renders.)
2. Press the **paint roller** button on a model's row (or right-click, **Paint textures in Substance Painter**).
3. A dialog lists each material of the model and its textures:
   - **Ticked** textures are sent back to the game when you're done.
   - **Unticked** ones stay in Painter for reference only. The reason is shown, for example that the texture is a
     shared game texture.
   - Under **Models sharing these materials** you can add other models that use the same material, such as the
     body parts that share your skin texture, so you can paint across them.
   - For game textures that no mod replaces yet, enter a name for the new mod.

   <!-- SCREENSHOT: images/plugin/painter-dialog.png | The Paint in Substance Painter dialog listing materials and ticked textures -->

4. Press **Send to Painter**. Painter opens the project (and starts, if it isn't running).
5. Paint. Each material is its own **texture set**, and your current textures are its bottom layer, called
   **XIV original**. Paint on layers above it.

   <!-- SCREENSHOT: images/painter/project.png | Substance Painter with the project open, the XIV original layer and the XIV Instant Edit panel -->

6. In Painter's **XIV Instant Edit** panel, press **Send to game**. The game updates once, with all changed
   textures at the same time.

Send as often as you like. Textures you haven't changed are left alone, and if you undo all your changes in Painter,
the original file comes back exactly.

## What you see in Painter

The project is set up to look like the game:

- Painter's channels follow each material's shader: base colour, normal, opacity, roughness, specular level and
  AO where they fit, and labelled extra channels for the rest.
- Parts hidden by your gear or mod options stay hidden.
- See-through materials (lashes, brows, lace) are transparent.
- Textures that aren't square keep their proportions.
- Hair and dyeable gear show their in-game colours.

## Saving and coming back later

Save the Painter project wherever you like, with Painter's own **File > Save**. Reopening it later links it to
Instant Edit again. Painter's own save and export work as usual.

Painter projects are also listed in the plugin's **Sessions** tab, where you can open or discard them. Discarding
a project means Painter can no longer send its textures; the saved Painter file, your mods and backups stay.

## Good to know

- Every texture sent back goes through a normal [texture session](Editing-Textures#managing-sessions), with a
  backup and the texture's original compression.
- If a texture is also used by meshes outside the project, only the areas under this project's UV islands are
  taken from Painter. A fill layer can't overwrite the rest of the texture.
