Everything is in the **IE - Instant Edit** tab of the 3D Viewport's sidebar (press **N**).

![The add-on's sidebar](images/blender/overview.png)

| Panel | What it's for |
|---|---|
| **Instant Edit** | Models from the game, the export target and **Quick Export**. See [Editing a model](Editing-a-Model-in-Blender). |
| **Mesh Groups** | The model's groups, parts, attributes and materials, as the game sees them |
| **Pose** | Shows an armature in one of its actions or its rest pose. Exports always use the rest pose. |
| **Simple Export / Import** | MDL, FBX and glTF files on disk, without the game. It also imports DAE. **Save to Stash** puts an MDL in the plugin's File Stash. |
| **Backups** | Copies of models before an export replaces them. See [Backups and undo](Backups-and-Undo). |
| **Options** | Settings for imports and exports, listed below |
| **Tools** | Tools for meshes and armatures, listed below |

## Mesh Groups

<img src="images/blender/mesh-groups-drag.gif" alt="Dragging a mesh part into an empty slot" width="400">

- Click a part to select it. **+** adds an attribute; click an attribute to remove it.
- Click a grip, move the pointer, and click again to reorder parts and groups.
- **Untangle Mesh Groups** fixes parts that share a number or a material.
- Right-click a part for **Duplicate with Backfaces**, **Duplicate with Modifiers Applied** and
  **Remove Hidden Vertices**.
- If meshes are named like `Collar 2.1` (from TexTools), rename them with **Tools > Move Mesh IDs to Front**.
- To name meshes `Collar 2.1` yourself, tick **Options > Import > Mesh IDs at End**.
- Exports set UV2, vertex colours and hair flow the way the game's own models have them.

## Options

| Option | What it does |
|---|---|
| **Offset Clashing Mesh IDs** | Gives imported meshes new numbers when theirs are taken |
| **Keep Shape Keys** | Exports shape keys. Off by default |
| **Reset Armature Scaling** | Exports as if the meshes and their armature were at scale 1 |
| **Auto Triangulate** | Adds a Triangulate modifier on export to meshes that need one |
| **Hair Wind** | Makes hair sway: [Export targets](Export-Targets-Options-Mods-and-Mashups#quick-export-options) |
| **Calculate Heels Offset** | Works out the SimpleHeels offset of shoes on export |

## Tools

| Tool | What it does |
|---|---|
| **Remove Hidden Vertices** | Deletes skin no camera can see, such as under a top |
| **Apply Racial Scaling...** | Reshapes meshes for another race ([Racial scaling](Racial-Scaling)) |
| **Combine Armatures...** | Joins several armatures into one |
| **Move Mesh IDs to Front** | Renames meshes like `Collar 2.1` to `2.1 Collar` |
| **Clear All Contexts...** | Forgets where the models in this file came from |
| **Cache**, **Diagnostics** | Open those folders |

**Split by Material** is in the Material Properties menu. It splits a mesh into one mesh per material.

Blender listens for the plugin on port **42424**. If you change it in the add-on's preferences, change it in the
plugin's [Settings](Settings) too.
