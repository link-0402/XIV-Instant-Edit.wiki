Open Settings with `/iesettings` or the cog in the main window's header. **Run setup again** reopens the setup window.

<img src="images/plugin/settings-editors.png" alt="The Settings window on the Editors tab" width="650">

| Tab | What's there |
|---|---|
| **General** | The author name for new mods, and **Copy report** for [bug reports](Troubleshooting-and-FAQ#reporting-a-bug) |
| **Editors** | Blender, Magic Fit, your texture editor, Substance Painter and the sound tools |
| **Cache** | The cache folder, cleanup, and what the Timeline reads from your mods |
| **Interface** | Lists, GPose, notifications and the Mod Browser |
| **Advanced** | Ports and the files new hair materials start from |

Options you change often are under the **sliders** in the plugin window.

## General

**Author** is written into every new mod Instant Edit creates, including mods from the Mod Browser's build window.

## Editors

| Section | What it does |
|---|---|
| **Blender** | Installs or updates the add-on in each Blender it finds. Quick Export needs it. **Add Blender manually** adds one unpacked from a ZIP |
| **Magic Fit** | Installs the optional add-on for weight transfer, body fit and resizing |
| **Texture editor** | Picks the editor a texture opens in, and installs its save scripts |
| **Substance Painter** | **Paint textures in Substance Painter** turns on the roller, **Paint my skin** and the Painter dot. Also installs the Painter plugin |
| **Sound tools** | **Download** gets yt-dlp and ffmpeg, which the Timeline needs for YouTube links and sound files other than .wav, .ogg and .scd |

## Cache

| Setting | What it does |
|---|---|
| **Change** | Picks another cache folder. It can't be a temp folder. Your backups move with it when Instant Edit reloads |
| **Automatic cache cleanup** | Removes old cache files. Open sessions and unsaved edits stay |
| **Keep for** | How many days backups, Game Files exports and undo for Timeline edits are kept, from 7 to 90 |
| **Read my installed mods** | Off by default. Lets the Timeline find skeletons and expression sets in your mods |
| **Rebuild skeleton library** | Use after installing, updating or removing skeleton mods |
| **Rebuild expression sets** | Use after installing, updating or removing expression mods |
| **Libraries** | Mods whose files the Timeline's pickers list |

In **Libraries**, pick a mod in **Add a mod**, or **New expression library** to start one. Tick **Sounds**,
**Effects** or **Expressions** on its row. Faces saved to a library go into the mod ticked for **Expressions**. **Edit**
on a sound library opens the Sound library window: [Timeline sounds](Timeline-Sounds#sound-libraries).

## Interface

| Setting | What it does |
|---|---|
| **Refresh On Screen when Penumbra or Glamourer changes** | Reloads On Screen when a mod setting changes or a character redraws |
| **Show model thumbnails on hover** | A shaded preview of Dawntrail models. Textures and materials always preview |
| **Show the Timeline icon in GPose** | A small icon at the top left opens the Timeline |
| **Show notifications** | Also shows warnings, errors and results as Dalamud notifications |
| **Show mod images and texture previews** | Images on library tiles and texture previews in mod windows |
| **Tile size** | How large the Mod Browser's tiles are. **Reset pane sizes** puts the panes back |
| **Tours** | **Show tour hints on new windows** points out a window's tour the first time you open it. **Reset tours** marks every tour as not taken |

## Advanced

| Setting | What it does |
|---|---|
| **Blender port** | Must match **Blender Listen Port** in the add-on's preferences |
| **Listener port** | Where Blender and Painter send their exports back |
| **Painter port** | Where the Painter plugin listens |
| **Base mask**, **Base normal** | The colour of a new hair's mask and normal. The alpha comes from the hair. Without them, both are made from the diffuse |

Only change a port if another program already uses it.
