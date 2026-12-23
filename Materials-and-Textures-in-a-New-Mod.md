In the [build window](Building-a-New-Mod), each item's **Set-up** holds its materials and their texture slots. Select a
material or texture to change it in the inspector on the right.

<!-- SCREENSHOT: images/plugin/build-material.png | The build window's Set-up with a material selected and its texture slots, the inspector showing Source -->

## Add materials

**+ Material** offers:

| Choice | What it does |
|---|---|
| **Paste** | A material you copied from another item |
| **From a preset** | A ready material: Gear, Glass, Skin, Hair, Iris, Face Tattoo, Matcap, Metal and more. **(suggested)** marks the one that suits the item. |
| **Empty** | Just a shader. Add slots with **+ Texture slot**. |
| **Match vanilla materials** | The materials of the game's own model for this item |
| **Fit to model** | One material for each material the model names |

Drop a model from the [File Stash](The-File-Stash) onto an item with no materials, and it gets one material per material
in the model, with textures from the stash.

## Texture sources

Pick a texture's **Source** in the inspector:

| Source | What it makes |
|---|---|
| **File** | A png, jpeg, tga or dds image, converted, or a `.tex` used as it is |
| **Variants** | Several images, each an option in one Penumbra option group |
| **Dummy** | A plain placeholder, so no image is needed. **Cloth** and **Metal** suit a mask |
| **Dyeable** | The index and colour rows from this diffuse, so the item takes dyes |
| **Add alpha** | A normal map with an opacity map added |
| **From diffuse** | A normal map from the diffuse's shading, for ports without a usable normal. **Strength** 0 is flat, and **Alpha** adds an opacity map. |
| **Generated** | On a hair mask: a mask made from the diffuse |
| **From maps** | A mask from another game's maps: roughness in green, ambient occlusion in red and blue. A packed map (`_ORM`) can go in every box |

## Dyeable materials

1. Pick **Dyeable** as the diffuse's **Source**. For colour variants, pick the one it is made from. **Fit to model** also
   asks which materials to make dyeable.
2. Press **Edit parts** to see the colour parts it found. **Grouping** joins or splits them.
   To correct them by hand, click areas in the picture, then **Move to**, **Split** or **Change pair**.
3. **Part masks** makes each black and white mask a part of its own, with the dye it takes. **Find masks** looks for
   them in the stash.
4. Each part gets its own colour row pair, which takes a dye.

## Good to know

- On a material, a preset and **Apply** swap its shader and texture slots. Slots that match keep their files.
- Normals from other games are written fully opaque. **Green** keeps an OpenGL normal map and flips a DirectX one;
  **Auto** tells them apart for you.
- The **Metal** preset gives a material gold colour rows and placeholder textures, so it shines with no textures of your own.
- New textures pick their compression on their own. They stay uncompressed if compressing would change how they look.
- To pick a texture's compression yourself, use **Format** in the inspector.
- **Translucent** on a material blends its see-through parts, and **Backfaces** draws faces seen from behind.
- A new hair's mask starts from the **Base mask** in [Settings](Settings) > **Advanced**. The **Base normal** is for hair
  without a diffuse.
- **Paste material** on an option pastes a separate copy, used only while that option is on.
- **Postfix** sets the end of a texture's name. In a [mod window](Mod-Windows) you can type its whole game path.
