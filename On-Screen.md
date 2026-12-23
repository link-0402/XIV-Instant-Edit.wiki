**On Screen** lists what you, your minion, mount and summon load right now, and which mod each file comes from. Every
row can be sent to an editor from here.

<img src="images/plugin/on-screen.png" alt="On Screen with the face and a jacket expanded, and a material hovered showing its textures" width="750">

## Find a file

- Type in the search box to find names, mods and paths.
- **All** shows each actor's **Character features**, **Gear** and **Other** parts as a tree. Pick **Models**,
  **Textures** or **Materials** to list only those rows.
- Rows are coloured by type, and textures by their use: base, normal, mask or index map.
- **Include vanilla** also lists files no mod replaces. Editing one makes a new mod.
- The list refreshes when your character's files change. The refresh button in the toolbar, or
  `/ie refresh`, reads it again.
- Your character's modded VRAM and triangle count show next to the filters, hidden gear included. Hover either one
  to see what each item costs, largest first.

## Row buttons

| Button | On | What it does |
|---|---|---|
| **Pencil** | Model | Edits it in Blender: [Editing a model in Blender](Editing-a-Model-in-Blender) |
| **Roller** | Model | Paints its textures in Substance Painter, once Painter is on in [Settings](Settings): [Painting in Substance Painter](Painting-in-Substance-Painter) |
| **Wand** | Gear model | Adds, swaps or moves the item's effect and sound: [Item effects](Item-Effects) |
| **Brush** | Texture | Edits it in your image editor: [Editing textures](Editing-Textures) |
| **Palette** | Material | Opens the Material window: [Editing materials](Editing-Materials) |
| **Pencil** | Animation | Sends it to Blender: [Animations in Blender](Animations-in-Blender) |
| **Dots** | Any row | More actions |

## The dots menu

Right-click a row, or press its dots, for more:

| Item | What it does |
|---|---|
| **Edit model parts** | Removes a model's parts or gives them toggles: [Model parts](Model-Parts) |
| **Edit here** | Opens the texture in the [Texture Editor](The-Texture-Editor) |
| **Edit as a separate copy** | Edits a copy only its material uses. Other materials keep the original. |
| **Make unique** | Gives its material its own copy of the texture. Other materials keep the original. |
| **Copy into material's mod** | Copies a texture from another mod, such as a MatCap library's, into the material's mod |
| **Resize texture** | Makes it smaller, from 4096 down to 128, keeping its shape |
| **Replace with dummy texture** | Puts a plain texture in its place, such as a flat normal map |
| **Copy game path**, **Copy resolved path** | Copies the path the game asks for, or the file it gets |
| **Open containing folder**, **Open in Penumbra**, **Open mod** | Shows the file, or its mod in Penumbra or a [mod window](Mod-Windows) |

Resizing and dummies can be undone from the same menu.

## Replace a texture by dropping

1. Drag an image (PNG, JPEG, TGA, DDS or .tex) from Explorer onto a texture row.
2. Hold it there until the row lights up, about a second, then let go.
3. **Undo replace** in the dots menu puts the old texture back.

Drag one texture row onto another to copy it there. A texture no mod replaces asks for a name for its new mod first.

## Hover

- Hover a texture for a preview. Hold **Shift** to see it larger, with its alpha.
- Hover a material to see its textures and light up the parts of your character it covers.
- Hover a model for its details and a small 3D preview. **Show model thumbnails on hover** in
  [Settings](Settings) > **Interface** turns the preview on or off.

## Good to know

- A texture edit changes everything that uses the same file. Use **Edit as a separate copy** to change one material only.
- Gear your other gear hides, such as legs under a robe, isn't listed.
- Textures the game shares between many materials, like its blank ones, can't be edited.
