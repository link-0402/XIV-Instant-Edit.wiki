The **build window** (Beta) makes a new mod from another game's gear, weapons or animations. Open it from the
[Mod Browser](The-Mod-Browser) with **Build a new mod**.

<img src="images/plugin/build-window.png" alt="The build window's Set-up: the mod's options on the left, an item's model, material and texture nodes in the middle, and the item's settings on the right" width="1000">

1. **Add from game**: pick the FFXIV gear, weapon, minion, mount, feature or animation to replace.
2. **Set-up**: drop your models and textures on its nodes.
3. Optional: make groups of options and choose what goes into each (**Goes into**).
4. **Build**: writes the mod into Penumbra.

Building again updates the same mod. **Edit built mod** opens it in a mod window, which has the same panes.
**Start over** empties the build window. **Undo** (Ctrl+Z) and **Redo** (Ctrl+Y) step through your changes.

```mermaid
flowchart LR
    G[Add from game] --> S[Set-up: models, materials, textures]
    ST[File Stash] -.->|drag files| S
    S --> O[Groups and options]
    O --> B[Build mod]
    B --> P[Penumbra mod]
    P -.->|Edit built mod| W[Mod window]
```

## Add from game

- Pick a kind: **Gear**, **Weapons**, **Minions**, **Mounts**, **Hair**, **Face**, **Tail**, **Ears** or **Animations**,
  then search by name or model ID.
- Press **+** on a tile, or drag it onto the list on the left.
- **modded** marks items your mods already change. **set up before** brings back a set-up you made earlier.
- For gear, the layers button finds item sets with free slots.
- The star shows only what you have set up.

## Set-up

- Each race gets a model node. Drop a `.mdl` on it, or several to make variants, each its own option.
- Materials and textures sit to the right of their model, joined by wires: [Materials and textures in a new mod](Materials-and-Textures-in-a-New-Mod).
- Drag a wire from a model's material slot onto a material, or from a material's texture slot onto a texture, to use
  that one.
- Hold **Ctrl** and turn the mouse wheel to zoom the nodes, or set **Node size** in Settings.
- **Files** shows every file **Build mod** will write, with what you picked on the left marked. A red file's source is
  missing, so Build skips it. **Go to** opens the part that makes a file.
- **+ Effect** gives gear a glow or particles from the game, your effect libraries or an `.avfx` file ([Item effects](Item-Effects)).
- A gear model with part tags (`atr_tv_a` to `atr_tv_j`) gets a **Parts** group in the list. Select it to name it and
  its parts, choose which start on, or leave it out.
- Select **Metadata** to set which parts of other gear the item hides, or a hair's skeleton, in the inspector.
- Models and textures come from your folders or the [File Stash](The-File-Stash).

## Animations

1. In **Add from game**, pick **Animations**, then **Emotes** or **Other animations**.
2. Drop a `.pap` on an animation's row. Add a `.tmb` to change its timing, sounds or effects.
3. Under **Races**, keep **Every race** or pick **Custom races**.

## Build

- **Build mod** writes the mod into Penumbra's mod folder. Turn it on in your collection and redraw.
- The report lists what was written. **Problems only** narrows it, and **Copy report** copies it.
- The **Checklist** checks your set-up against the files on disk. Click a line to go to it.
- **Overview** holds the mod's name, description, author, version, website and tags. Author, version and website are
  shared by every mod you build; set a default **Author** in [Settings](Settings) > **General**.

## Good to know

- A minion or mount changes every colour of its model; the **shared model** badge names them. Chocobo and magitek
  mounts are one item per part.
- Drag an option onto another option, the default files or a group's option of the same name to move it there. Drag
  a group onto another group to merge them: options of the same name become one.
- Select an option to see what it changes. Parts it leaves alone are dimmed: drop a file on one, or right-click it and
  pick **Change in this option**, to give the option its own. **Use the one underneath** takes it away again.
- When a later group changes the same part, the part names that group, and its menu lets this option win instead.
- Right-click a group or option to rename it, **Copy** it or **Cut** an option, then paste. A copy is pasted with the
  same names and what its options change. A cut option moves with what is in it.
- **Start over** also clears the name and description. **Undo** brings them back, with the set-ups, and a built mod
  stays in Penumbra.
- Undo steps last until the plugin unloads. Mod windows save as you go; undo their changes in the **History** tab.
