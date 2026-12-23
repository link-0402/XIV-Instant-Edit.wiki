The plugin window is where every edit starts. Open it with `/ie`.

<img src="images/plugin/window-overview.png" alt="The whole plugin window: tabs, status dots, refresh, options button, list and status strip" width="650">

## Tabs

| Tab | Shows |
|---|---|
| **On Screen** | What you, your minion, mount and summon load right now, and which mod each comes from: [On Screen](On-Screen) |
| **Mod Browser** | Every mod in your library: [The Mod Browser](The-Mod-Browser) |
| **Game Files** | The game's own models: [Game Files](Game-Files) |
| **History** | Your open texture edits and Painter projects, then every save with **Undo**: [Backups and undo](Backups-and-Undo) |
| **Quick Actions** | Tasks for your whole character: [Quick Actions](Quick-Actions) |

Two buttons next to the tabs open windows of their own: **Animations** opens the Timeline
([Editing animations](Editing-Animations)) and **Physics** opens the [Physics window](Body-Physics).

## Toolbar

- The **status dots** show Penumbra, Blender and Painter. Green means ready. Anything else is explained in
  [Troubleshooting](Troubleshooting-and-FAQ). The Painter dot shows once Painter is turned on in Settings.
- The **refresh** button reads On Screen again.
- The **sliders** open the [import and export options](#import-and-export-options).
- The **status strip** at the bottom shows the latest message. The clock lists older ones. A long job shows **Cancel**
  there.

The title bar has buttons for Ko-fi, the Discord, the changelog, Settings and the tours.

## Import and export options

The **sliders** in the toolbar hold the options for what goes to Blender.

| Option | What it does |
|---|---|
| **Remove imported armature and use existing skeleton** | Attaches models to your own armature. Type its name under **Skeleton object** |
| **Apply racial scaling for model import** | Reshapes models made for another race to yours: [Racial scaling](Racial-Scaling) |
| **Apply textures and materials** | Shows the model with its textures in Blender. They're for preview only |
| **Exclude body and general materials** | Leaves skin, piercing and pube materials as coloured placeholders |
| **Blender armature** | The armature that animations go onto: [Animations in Blender](Animations-in-Blender) |
| **Key bone scale** | Also keys bone scale in those animations |

## Tours

The **Tours** button in the title bar lists short guided tours in three groups:

| Group | Covers |
|---|---|
| **General** | Finding a file, editing a texture, a model or a material, building a mod, Quick Actions, undoing a save |
| **Animation** | A first edit, cuts and speed, bones and keys, layers, sounds and faces, loops and fixes, partners and saving |
| **Physics** | Simple mode, Advanced mode, fitting to your body and collisions, chains and points |

A tour dims the window and points at one control at a time. Steps marked **Your turn** wait for you to do it. Saves in a tour always go into a new mod.
Close a window the tour needs and it pauses: **Go on** in the Tours window picks it up again.

Many windows also have a **Tour** button in their own title bar.

## Commands

| Command | Does |
|---|---|
| `/ie` | Opens or closes the window. The first time, it runs setup. |
| `/iesettings` or `/ie settings` | Opens [Settings](Settings) |
| `/ie screen`, `/ie mods`, `/ie game`, `/ie quick` | Opens that tab |
| `/ie textures` | Opens your open texture edits in the **History** tab |
| `/ie changes` | Opens the changelog |
| `/ie build` | Opens the [build window](Building-a-New-Mod) |
| `/ie timeline` | Opens the [Timeline](Editing-the-Timeline) |
| `/ie physics` | Opens the [Physics window](Body-Physics) |
| `/ie tour` | Opens the [Tours](#tours) |
| `/ie refresh` | Reloads On Screen |
| `/ie cam` | Turns the [free camera](Editing-the-Timeline#free-camera) on or off |
