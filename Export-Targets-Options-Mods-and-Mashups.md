The menu above **Quick Export** decides where the model is saved.

<img src="images/blender/export-targets.png" alt="The export target menu" width="400">

| Target | What it does |
|---|---|
| **In Place** | Overwrites the file you imported |
| An option | Overwrites that option's model |
| **New Option...** | Adds an option to that group |
| **New Group...** | Adds a new group to the mod |
| **Save as New Mod...** | Makes a new mod |
| **Create Mashup...** | Combines models from several mods into a new mod or group, with all their materials and textures. Shows once the export has two or more imported models, in place of **Save as New Mod...** |
| **Save as c0801 Model** | Saves gear reshaped for your race as your race's own model ([Racial scaling](Racial-Scaling)) |

If the menu shows **Load Mod Options**, click it to load the mod's groups.

## Mashups

1. Send the models from each mod into one scene and combine them. Keep their collections visible.
2. Pick **Create Mashup...** in the menu. The export button now reads **Create Mashup...** too: press it.
3. Choose **New Group** or **New Mod** and a name. **Bundle Dependencies** also copies materials and textures from
   mods outside the mashup.

<img src="images/blender/mashup-dialog.png" alt="The Create Mashup dialog: Destination New Group or New Mod, the group name and Bundle Dependencies" width="476">

## Quick Export options

They're under the gear next to **Quick Export**.

| Option | What it does |
|---|---|
| **Parts** | Which parts of the model to export |
| **Shortcut** | A key for Quick Export |
| **Create Penumbra Attribute Group** | Adds a group that turns parts with attributes on and off |
| **Hair Wind** | Makes exported hair sway in the wind |
| **Export Magic Fit Sizes** | Exports the model at every size you picked |

### Attribute toggles

Give parts attributes with **+** in Mesh Groups, such as `atr_tv_a` for part a of a top, then tick
**Create Penumbra Attribute Group**. To add toggles without Blender, use [Model parts](Model-Parts).

### Hair wind

Hair near the scalp stays still and the ends move, following the hair's bone weights. **Wind Strength** sets how much the
ends sway. Hair that already has a wind colour (`vc1`) keeps it.

### Magic Fit sizes

Each size becomes an option of one group: [Multi-size export](Multi-Size-Export).
