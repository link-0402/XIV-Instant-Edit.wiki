The **Texture Editor** edits a texture inside the game. Adjust its channels or paint on it, and your character updates
a second later. Open it with **Edit here** in a texture's menu in [On Screen](On-Screen).

<img src="images/plugin/texture-editor.png" alt="The Texture Editor on a gear normal map, with the brush picked and a Levels adjustment on the right" width="750">

1. Press **Add** for an adjustment: **Levels**, **Threshold**, **Invert**, **Copy channel**, **Fill**, **Hue** or an
   **Overlay**. Each can be turned off or deleted.
2. Or paint with the **Brush**, **Eraser**, **Colour picker** and **Fill**.
3. Press **Save**. **Revert** drops every change since the last save.

## Painting

| Tool | Settings |
|---|---|
| **Brush** | Colour, **Size**, **Opacity**, **Hardness** |
| **Eraser** | **Size**, **Opacity**, **Hardness**. Paints the original texture back. |
| **Colour picker** | Click the texture to take its colour |
| **Fill** | Colour, **Tolerance**, **Contiguous** |

**Paints** picks the channels a tool changes (R, G, B, A). **Only paint on** keeps the paint inside:

- **Colorset rows**: the rows you pick, on gear with an index map.
- **This model's UVs**: the parts of the models on screen that use this material.

## Overlays

**Add** > **Overlay** puts an image (PNG, JPEG, TGA, DDS or TEX) over the texture, stretched to fit.

- **Opacity**, **Blend** (Normal, Multiply, Screen) and **Paints** set how it mixes in.
- **Mirror** copies it to the other side of the body or face (**Both sides**) or moves it there (**Other side**). It's
  greyed out where both sides share the texture, as on vanilla bodies and faces.
- Pick the overlay in **Paint on** to paint, erase or fill on it. With **Both sides**, your strokes show on both sides.
- On a face made with **Make face asymmetric**, an overlay made for one side of the face fits the right side and is
  mirrored to the left.
- **Save** puts the overlays into the texture. You can still change or delete them later.

## Viewing

- Show **RGBA**, **RGB**, a single channel, **Before** or **UV lines**.
- Scroll to zoom, and drag with the middle mouse button to pan.
- **Ctrl+Z** undoes paint and adjustments, and **Ctrl+Y** redoes them.

## Good to know

- Adjustments, paint and overlays stay editable after **Save**, also when you open the texture again later, as long as
  its file is unchanged.
- Every save makes a backup first and is listed in the **History** tab ([Backups and undo](Backups-and-Undo)).
- **Edit as a separate copy** in the same menu opens a copy only this material uses.
- Closing with unsaved changes asks to **Save**, **Discard** or **Keep editing**.
- While the editor is open, the texture's session in the **History** tab waits for it to close.
- Sizes must be a multiple of 4 on each side, up to 8192.
- To edit in Photoshop, GIMP or Krita instead, use the **brush**: [Editing textures](Editing-Textures).
