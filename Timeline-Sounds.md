Sounds play from the **Sounds** lane of the [Timeline](Editing-the-Timeline). They can come from any mod, the game,
your own files or a YouTube link.

<img src="images/plugin/timeline-sound.png" alt="A game sound selected on the Sounds lane, with its panel: Plays, the Sound file section with Volume, and two alternatives" width="800">

## Add a sound

1. Right-click the **Sounds** lane where the sound should start and pick **Add sound here**.
2. Pick a sound. **From** narrows the list to one mod, a library or the game. Search by name, emote or path.
3. Or press **Import file** for your own .wav, .ogg or .scd, or **From link** for a YouTube link.

Import your own sounds (wav, ogg or scd) and effects (avfx). They are saved into the mod with the animation.
A copy of the mod made outside Instant Edit can lose those files: the save row then warns that a sound has no file.

Sounds can also come from a YouTube link, or from mp3, video and other audio files. The required tools, yt-dlp and ffmpeg, download once from Settings or when first needed.

## Change a sound

Select a sound and open **Sound file** in its properties: change the **Volume**, each alternative's **Chance**, add or
replace sounds, and press the speaker to listen in game. If other animations use the same file, Save asks whether
to change it **Everywhere** or **Only here**.

To cut a sound short, drag its bar's right end, or drag right of its start to trim the beginning. **Plays** and **Fade out** in **Sound file** do the same by number, and **End at playhead** cuts it where the playhead is. Lip sync follows the cut.

| Setting | What it does |
|---|---|
| **Plays** | **Once** or **Keep looping** |
| **Fades with distance** | Off plays the sound at the same volume everywhere |
| **Stops with the animation** | Off lets the sound play to its end |
| **Bind point** | Plays the sound from a point on the character, such as a hand |
| **Which sound** | For a random set: any of them, or only one |
| **Across a cut** | **Cut with the motion**, or **Leave whole** |
| **Sound file** > **Volume** | Louder or quieter, from -24 to +24 dB |
| **Sound file** > **Plays**, **Fade out** | Where the sound starts and stops, and how long it fades. **Full length** resets them. |
| Alternatives | The sounds of a random set, each with its **Chance** and **Volume**. **Even chances** and **Match lengths** even them out. |
| **More** | **Full volume within**, **Silent past**, **Channel** and **Loop** |

A random set plays at most 16 sounds; the game skips any past 16.

## Sound libraries

To keep imports in a sound or effect library instead, add the mod under **Libraries** in [Settings](Settings), then pick it in the picker's **Save to**. The files go into that mod when you save, and the picker's **From** filter lists the library's files.

To add, change or remove a library's sounds without an animation, click **Edit** on its row in **Libraries**. The Sound library window has the same sound controls and one **Save** for all of it, which you can undo from the **History** tab.

<img src="images/plugin/sound-library.png" alt="The Sound library window with a library picked, its sounds listed and one selected" width="700">

- **Add sounds** imports files into the library, or drop audio files on the list. Right-click a sound to **Remove** it.
- **Revert** drops the changes you haven't saved.

## Good to know

- **Add lip sync** on a sound makes lips that follow it: [Faces and lip sync](Timeline-Faces-and-Lip-Sync).
- A link layer can carry a sound. The sound starts at the link's **Start** frame, or at the link's position when **End** is empty.
- A Penetration layer can play a sound at each stroke, an Impact layer at each hit: [Bone layers](Bone-Layers).
- **Sounds to** in the Save window picks where new sounds go: [Saving animations](Saving-Animations).
