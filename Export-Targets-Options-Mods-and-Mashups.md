The menu above **Quick Export** decides where the model is saved.

<img src="images/blender/export-targets.png" alt="The export target menu" width="400">

| Target | What it does |
|---|---|
| **In Place** | Overwrites the file you imported |
| An option | Overwrites that option's model |
| **New Option...** | Adds an option to that group |
| **New Group...** | Adds a new group to the mod |
| **Save as New Mod...** | Makes a new mod |
| **Create Mashup...** | Combines models from several mods into a new mod or group, with all their materials and textures |
| **Save as c0801 Model** | Saves gear reshaped for your race as your race's own model ([Racial scaling](Racial-Scaling)) |

If the menu shows **Load Mod Options**, click it to load the mod's groups.

## Mashups

1. Send the models from each mod into one scene and combine them. Keep their collections visible.
2. Pick **Create Mashup...** and press **Quick Export**.
3. Choose **New Group** or **New Mod** and a name. **Bundle Dependencies** also copies materials and textures from
   mods outside the mashup.

<img src="images/blender/mashup-dialog.png" alt="The Create Mashup dialog: Destination New Group or New Mod, the group name and Bundle Dependencies" width="476">

## Attribute toggles

Give parts attributes with **+** in Mesh Groups, then tick **Create Penumbra Attribute Group** in the Quick Export
options under the gear icon. The mod gets a group that turns those parts on and off, such as `atr_tv_a` for part a of
a top.

## Hair wind

Tick **Hair Wind** in the Quick Export options to make exported hair sway in the wind. Hair near the scalp stays
still and the ends move, following the hair's bone weights. Raise **Sway** and **Sway limit** on the hair's material
to make the movement bigger. Hair that already has a wind colour (`vc1`) keeps it.

## Magic Fit sizes

Needs [Magic Fit](https://github.com/link-0402/MagicFit) and Blender 5.2.

1. Pick sizes in Magic Fit's **Resize** panel.
2. Tick **Export Magic Fit Sizes** in the Quick Export options.
3. Pick **New Group...** or an option of the group, and press **Export N Sizes**. Each size becomes an option.

<img src="images/blender/magic-fit-sizes.png" alt="The Instant Edit panel with Magic Fit sizes on: a new Sizes group, the Export 12 Sizes button and the sizes it exports" width="362">
