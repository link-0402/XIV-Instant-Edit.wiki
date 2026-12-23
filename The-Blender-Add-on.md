Everything is in the **IE - Instant Edit** tab of the 3D Viewport's sidebar (press **N**).

![The add-on's sidebar](images/blender/overview.png)

| Panel | What it's for |
|---|---|
| **Instant Edit** | Models from the game, the export target and **Quick Export**. See [Editing a model](Editing-a-Model-in-Blender). |
| **Mesh Groups** | The model's groups, parts, attributes and materials, as the game sees them |
| **Pose** | Shows an armature in one of its actions or its rest pose. Exports always use the rest pose. |
| **Simple Export / Import** | MDL, FBX and glTF files on disk, without the game. **Save to Stash** puts an MDL in the plugin's File Stash. |
| **Backups** | Copies of models before an export replaces them. See [Backups and undo](Backups-and-Undo). |
| **Tools** | Remove Hidden Vertices, Apply Racial Scaling, Combine Armatures, naming helpers |

## Mesh Groups

<img src="images/blender/mesh-groups-drag.gif" alt="Dragging a mesh part into an empty slot" width="400">

- Click a part to select it. **+** adds an attribute; click an attribute to remove it.
- Click a grip, move the pointer, and click again to reorder parts and groups.
- **Untangle Mesh Groups** fixes parts that share a number or a material.
- Right-click a part for **Duplicate with Backfaces** and **Remove Hidden Vertices**.
- If meshes are named like `Collar 2.1` (from TexTools), rename them with **Tools > Move Mesh IDs to Front**.
- To name meshes `Collar 2.1` yourself, tick **Options > Import > Mesh IDs at End**.
- Exports set UV2, vertex colours and hair flow the way the game's own models have them.

## Tools

- **Remove Hidden Vertices**: deletes skin no camera can see, such as under a top.
- **Apply Racial Scaling...**: reshapes meshes for another race ([Racial scaling](Racial-Scaling)).
- **Split by Material**: found in the Material Properties menu; splits a mesh into one mesh per material.

Blender listens for the plugin on port **42424**. If you change it in the add-on's preferences, change it in the
plugin's [Settings](Settings) too.
