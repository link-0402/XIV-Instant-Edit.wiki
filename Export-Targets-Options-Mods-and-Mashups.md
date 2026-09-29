# Choosing where your export goes

When you press **Quick Export** in Blender, the **export target** menu above it decides where the model is saved.
Instant Edit sets up the mod folders, option groups and file paths in Penumbra for you.

<img src="images/blender/export-targets.png" alt="The export target menu" width="400">

## The choices

| Target | What happens | Use it when |
|---|---|---|
| **In Place** (default) | Overwrites exactly the file you imported. | You're fixing or tweaking a mod you use. |
| An existing option (listed under its group) | Overwrites the model file that option uses. | You want your edit in a different option of the same mod. |
| **New Option...** (under a group) | Adds a new option to that group, with your model. | You want to keep the original and add your version next to it. |
| **New Group...** | Creates a new option group in the mod you imported from. | You want a separate toggle for your change. |
| **Save as New Mod...** | Creates a brand-new mod with your model. | You want to keep your work separate from the original mod. |
| **Create Mashup...** | Combines models from two or more mods into one new mod or group, with every material and texture it needs. | You've mixed pieces of different mods into one outfit. |

If the menu shows **Load Mod Options**, click it once to load the mod's groups and options.

## Adding a new option to a mod

1. Open the export target menu and pick **New Option...** under the group you want.
2. Type the option's name in the **Option name** field that appears below the menu.
3. Press **Quick Export**.

The new option appears in Penumbra and is selected for your character.

## Creating a new option group

1. Pick **New Group...** in the export target menu.
2. Enter the group's name and the first option's name below the menu.
3. Press **Quick Export**.

## Saving as a new mod

1. Pick **Save as New Mod...**.
2. Press **Quick Export** and enter the new mod's name when asked.

> This works best for models sent from **On Screen**, where Instant Edit knows exactly which option your character
> is using.

## Making a mashup

A mashup is what you get when you take parts from several mods and combine them into one model, for example the
jacket from one mod and the sleeves from another.

1. Send each model you need from **On Screen** into the same Blender scene. Each arrives in its own
   `Instant Edit [...]` collection.
2. Combine and edit them as you like. Keep the collections visible for every mod you want in the mashup.
3. With models from two or more mods visible, the export target menu offers **Create Mashup...** (it replaces
   **Save as New Mod...**). Pick it.
4. Press **Quick Export**. A dialog asks:
   - **Destination**: **New Group** adds the mashup as a new option group in the selected Context's mod.
     **New Mod** creates a separate Penumbra mod.
   - **Group Name** or **Mod Name**.
   - **Bundle Dependencies**: also copy materials and textures from mods that aren't part of the mashup. Shared
     skin, body, pube and piercing materials always stay outside.
5. Press **Create Mashup**.

Instant Edit copies every material and texture the combined model needs and fixes up all the paths, so the mashup
works on its own.

<!-- SCREENSHOT: images/blender/mashup-dialog.png | The Create Mashup dialog with Destination, Mod Name and Bundle Dependencies -->

## Attribute toggles

Penumbra can hide mesh parts with **attributes** (for example a toggle that removes a collar).

1. Give the parts their attributes with the **+** button in [Mesh Groups](The-Blender-Add-on#mesh-groups).
2. Click the **gear** next to **Quick Export** and tick **Create Penumbra Attribute Group**.
3. Press **Quick Export**. The mod gets an option group that turns the attribute on and off.

<img src="images/blender/quick-export-options.png" alt="The Quick Export options with Create Penumbra Attribute Group" width="450">

## Models that can't be exported

The export panel lists everything that blocks the export, with the meshes to fix. The usual ones:

- A mesh isn't triangulated (add a Triangulate modifier).
- Some vertices have no bone weights.
- A mesh group has no material.
- The model was imported with racial scaling. Scaled imports are preview-only: re-import with racial scaling off
  to edit and export (see [Racial scaling](Racial-Scaling)).
