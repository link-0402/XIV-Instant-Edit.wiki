The **build window** (Beta) makes a new mod from your own models, textures and animations, such as gear ported from
another game. Open it from the [Mod Browser](The-Mod-Browser) with **Build a new mod**.

<img src="images/plugin/build-window.png" alt="The build window's Set-up: the mod's options on the left, an item's model, material and texture nodes in the middle, and the item's settings on the right" width="1000">

1. **Overview**: name the mod.
2. **Add from game**: pick the FFXIV gear, weapon, minion, mount, feature or animation to replace.
3. **Set-up**: drop your models and textures on its nodes.
4. Optional: press **New group** to make options, and choose what goes into each (**Goes into**).
5. **Build**: press **Build mod** to write the mod into Penumbra.

```mermaid
flowchart LR
    G[Add from game] --> S[Set-up: models, materials, textures]
    ST[File Stash] -.->|drag files| S
    S --> O[Groups and options]
    O --> B[Build mod]
    B --> P[Penumbra mod]
    P -.-> W[Mod window]
```

## Add from game

- Pick a kind: **Gear**, **Weapons**, **Minions**, **Mounts**, **Hair**, **Face**, **Tail**, **Ears** or **Animations**.
- Search by name or model ID. For hair, faces, tails and ears, pick a race and search by ID.
- Press **+** on a tile, or drag it onto the list on the left.
- **modded** marks items your mods already change. **set up before** marks items you set up earlier: adding one again
  brings the set-up back.
- For gear, the layers button finds item sets with free slots.
- The star shows only what you have set up.

## Set-up

- Each race gets a model node. Drop a `.mdl` on it, or several to make variants, each its own option.
- **Race model** adds another race. Under **In the game**, untick a race to turn off its own model.
- For an empty model to start from in Blender, add a material, set the model's **Source** to **Dummy** and press
  **Export a copy**.
- Materials and textures sit to the right of their model, joined by wires: [Materials and textures in a new mod](Materials-and-Textures-in-a-New-Mod).
- Drag a wire from a model's material slot onto a material, or from a material's texture slot onto a texture, to use
  that one.
- **+ Effect** gives gear a glow or particles from the game, your effect libraries or an `.avfx` file ([Item effects](Item-Effects)).
- Select **Metadata** to set which parts of other gear the item hides, or a hair's skeleton, in the inspector.
- A gear model with part tags (like `atr_tv_a` for part a of a top) gets a **Parts** group in the list. Select it to name
  it and its parts, choose which start on, or leave it out.
- **Files** shows every file **Build mod** will write, with what you picked on the left marked. A red file's source is
  missing, so Build skips it. **Go to** opens the part that makes a file.
- Hold **Ctrl** and turn the mouse wheel to zoom the nodes, or set **Node size** in [Settings](Settings).

Models and textures come from your folders or the [File Stash](The-File-Stash).

## Animations

1. In **Add from game**, pick **Animations**, then **Emotes** or **Other animations**.
2. Drop a `.pap` on an animation's row. Add a `.tmb` to change its timing, sounds or effects.
3. Under **Races**, keep **Every race**, or untick it and pick the races. **Custom races** gives one animation its own list.

Drop several `.pap` files on a row to make an option of each. **Files for an option** gives one option its own animation.

## Groups and options

Groups work as in a [mod window](Mod-Windows#groups-and-options), with the same types, keys and copy and paste.

- Select an option to see what it changes. Parts it leaves alone are dimmed: drop a file on one, or right-click it and
  pick **Change in this option**, to give the option its own. **Use the one underneath** takes it away again.
- When a later group changes the same part, the part names that group, and its menu lets this option win instead.
- Drag an option onto another option, the default files or a group's option of the same name to move it there. Drag
  a group onto another group to merge them.
- You can paste a file, option or group copied in a mod window here too. Groups that show or hide parts can't.

## Files, swaps and metadata

Select an option or **Default files** to add things that belong to no item:

- Drop files or folders on the box in the inspector. Files in game folders get their game path from them; for others you type it.
- **Add file swap** loads another game file in place of one.
- **Add metadata** covers what a piece hides, race models, variants, extra skeletons, visors, body sizes and more. Pick the
  item by name, and the entry starts with the game's own values.

## Build

1. Read the **Checklist**. It checks your set-up against the files on disk. Click a line to go to it.
2. Press **Build mod**. The new mod opens in a [mod window](Mod-Windows) and the build window closes.
3. Tick **Enabled** in the mod window's **⋮** menu and redraw to see it.

If files fail or are skipped, the build window stays open with a report. **Problems only** narrows it, and **Copy report**
copies it.

To change the mod, edit it in its mod window. Or open the build window again and press **Build again**, which replaces the
mod you just built. Close its mod window first. It works as long as you have not changed the mod since.

**Export as .pmp** saves the built mod as one file to share.

## Good to know

- **Undo** (Ctrl+Z) and **Redo** (Ctrl+Y) step through your changes until the plugin unloads.
- **Modpacks** saves the modpack under a name, and opens or deletes saved ones. It keeps the set-up, not your files, so
  leave those where they are.
- **Start over** empties the build window, the name and the description. **Undo** brings them back, and a built mod
  stays in Penumbra.
- To start with an empty mod, type a name in **Overview** and press **Build mod**.
- Author, version, website and tags are shared by every mod you build. Set a default **Author** in
  [Settings](Settings) > **General**.
- A minion or mount changes every colour of its model; the **shared model** badge names them. Chocobo and magitek
  mounts are one item per part.
