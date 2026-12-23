The **Material** window edits a material with every setting named, and shows your changes on your character before you
save. Open it with the palette button or **Edit material** in a material's menu in On Screen or Game Files, or
**Open in Material editor** in a mod window.

<img src="images/plugin/material-window.png" alt="The Material window on a gear material, with the Colour rows tab open" width="750">

1. Change the **Shader**, its switches, the **Textures** or the **Values**. Value and colour row changes show at once;
   changing the shader or a texture redraws your character.
2. On **Colour rows**, pick a pair to edit its two rows. Greyed pairs aren't used by the index texture.
3. **Presets** sets up an effect in one click and says what else it needs.
4. Press **Save** to write into the mod after making a backup, or into a new mod for a game file.

## Presets

| Preset | What it does |
|---|---|
| Metal | Rows reflect like metal; checks the mask |
| Glow | Rows (or the glow colour) light up |
| Scrolling pattern | A pattern scrolls across the rows, like RGB hair |
| Glass | See-through glass that bends what's behind it |
| See-through | The material's alpha shows through |
| Matcap | A matcap image shades it |
| Dyeable | Rows take dyes |
| Detail pattern | A fine pattern over the rows or skin |
| Velvet | Soft sheen at the edges |

**Rows to change** picks the rows the presets under **Looks** change. **Adjust mask** on **Metal** also changes the mask
to match.

## Dyes

- Press **Make dyeable** on the Diffuse texture to make a material with a diffuse dyeable. Each colour part of the
  diffuse gets its own pair. Click areas in the picture to move them to another part or split them.
- Pick preview dyes on **Colour rows**; **Bake** writes them into the rows.

## The dots menu

| Item | What it does |
|---|---|
| **Save as variant** | Saves your changes as a new option in the mod. The original stays. |
| **Save a copy into an option** | On a material from a mod window: gives one option its own version |
| **Discard changes** | Goes back to the saved file |
| **Undo last save** | Puts back the file from before your last save |
| **Clean up ignored settings** | Removes settings the shader ignores, after showing you the list |

## Good to know

- Hover a pair to see where it is on your character. **Show where** marks it on the index texture.
- On an older material, **Convert to Dawntrail** switches it to the current shader and rows while keeping its look.
- The eyedropper in the toolbar copies the colour row of a spot you click on your character. Paste it like a copied row.
- Drop an image on a texture to use it there. Save adds it to the mod.
- **Ctrl+Z** and **Ctrl+Y** undo and redo.
- Closing the window puts your character's own look back. Your unsaved changes stay.
