The **Timeline** window edits one animation like a video editor: its length, the sounds, faces, effects and props
it plays, and how it moves. Open it with the main window's **Animations** button, or in GPose with the small Instant Edit icon at the top left.

<!-- SCREENSHOT: images/plugin/timeline-window.png | The Timeline window with an emote open: lanes with events, a bone layer row, the side panel and the save footer -->

## Your first edit

1. Enter GPose and open the Timeline. In its **Animations** tab, pick an emote, such as a dance.
2. Press **C** to cut the motion at the playhead, select a part and press **Remove part**. The parts blend into each
   other ([Cut and loop](#cut-and-loop)).
3. Right-click the **Sounds** lane where the sound should play, pick **Add sound here** and choose a sound
   ([Sounds](#sounds)).
4. Click the **Add layer** row under the layers and pick **Offset layer** > **Offset layer**. Press **Pose in Bones window**
   and turn a bone. Each change keys it at the playhead ([Bone layers](#bone-layers)).
5. Press **Preview** to play it on your character. Nothing is saved yet.
6. Press **Save**, pick **New mod** under **Save to**, and press **Save** again. **Undo last save** puts it back
   ([Save](#save)).

## Basics

- Drag events to move them, and drag their edges to resize them. Double-click a lane to add an event, or right-click
  for more options.
- Type a new **Length** in the side panel with nothing selected, or drag the end of the ruler.
- Right-click an empty spot on a lane to add an expression, lip sync, sound, effect or 

  the layers adds a bone layer. **Import file** adds your own .wav, .ogg, .scd or .avfx.
- A duplicated or pasted sound or effect follows its original: change the original and the copies change too. **Choose**
  on any of them swaps the file for all. **Unlink** on a copy edits it on its own.
- You can also paste copied events into another actor's timeline, such as a partner's.
- A prop that bends gets a row under its actor. Click it to animate the prop: it follows you, starts still or starts
  from its saved motion, with layers on top. Its changes show in **Preview**.
- **From a mod** in the prop picker also lists rings, accessories and other gear. Items that bend follow the animation.
- Faces from different expression sets can share a timeline. Saving copies them into your **Instant Edit Expressions**
  library, for your race and face. **From** in the face picker shows one mod's faces, or the game's.
- A moving face has a **Speed** setting in the side panel, such as 50 for half speed.
- Open a face while your previewed body animation plays, and the body keeps playing with your edits under it.
- **Add lip sync** on a sound makes lips that follow it: the mouth opens with the sound and rounds or widens with its
  tone. They move with the sound and are made again on every save or preview. Some faces, like Angry or a big laugh,
  hold the mouth still, as with the game's own lips.
- Tick **Weight** under **Mouth open** to draw how wide the lips open over the sound, as with a layer's weight.
- The side panel shows what you select. With nothing selected, or when you click the Motion lane's name, it shows the
  clip's **Source**, **Length** and **Bones kept** (press **Edit** to untick bones).
- Notes show on one line under the controls. **+N notes** lists them all; a dismissed note comes back when it changes.

## Cut and loop

- With keys selected, **S** scales their timing around the playhead, **Ctrl+D** copies them to the playhead, and
  right-click offers **Reverse timing**.
- Press **C** to cut the motion at the playhead. Select a part to **Remove part**; the parts blend into each other.
- Drag a part to the right to leave a gap before it. A blend fills the gap. Drag it back to close the gap.
- Shift+drag a part's right edge, or set **Plays over** in its panel, to play only that part slower or faster.
- Pick **Play it again** under **Longer** in the Length popup so a longer clip repeats its motion instead of stretching
  it. **Repeat part** in the clip menu plays a part again in place.
- The clip band's end shows whether a loop starts over cleanly. Add **Close loop** to smooth one that jumps. Its **Smooth seam** rebuilds the frames at the seam.
- Sounds that play across a cut can be cut with it, so music stays in step.
- Actors whose clips have the same length and cuts stay in step: a cut, length, speed or blend on one happens on all of
  them, and so does its undo. A chain after **Clip** on the clip band shows the link; **Unlink timing** in the clip menu ends it.

## Sounds

Select a sound and open **Sound file** in its properties: change the **Volume** (up to 4000%), each alternative's **Chance**, add or
replace sounds, and press the speaker to listen in game. If other animations use the same file, Save asks whether
to change it **Everywhere** or **Only here**.

To cut a sound short, drag its bar's right end, or drag right of its start to trim the beginning. **Plays** and **Fade out** in **Sound file** do the same by number, and **End at playhead** cuts it where the playhead is. Lip sync follows the cut.

Import your own sounds (wav, ogg or scd) and effects (avfx). They are saved into the mod with the animation.
A copy of the mod made outside Instant Edit can lose those files: the save row then warns that a sound has no file.
A random set plays at most 16 sounds; the game skips any past 16.

To keep imports in a sound or effect library instead, add the mod under **Libraries** in [Settings](Settings), then pick it in the picker's **Save to**. The files go into that mod when you save, and the picker's **From** filter lists the library's files.
To add, change or remove a library's sounds without an animation, click **Edit** on its row in **Libraries**. The Sound library window has the same sound controls and one **Save** for all of it, which you can undo from the **History** tab.

Sounds can also come from a YouTube link, or from mp3, video and other audio files. The required tools, yt-dlp and ffmpeg, download once from Settings or when first needed.

A link layer can carry a sound. The sound starts at the link's **Start** frame, or at the link's position when **End** is empty.

## Effects

Select an effect and use **Look** to adjust tint, size, offset, colours and glow, or press **Reset look** to undo it.

In GPose, a selected VFX effect that starts at the character, not on a bone, shows a gizmo: drag it to move the effect. While the preview plays, its moves show without pressing Preview again.

<!-- SCREENSHOT: images/plugin/timeline-effect-look.png | An effect selected in the Timeline window, its Look section with a tint and a changed colour swatch -->

## Bone layers

Bone layers change the motion without Blender.

| Layer | Does |
|---|---|
| **Offset** | Turns, moves or scales bones by keys you set. **Key range** > **Near keys** changes only the frames within **Reach** of each key. |
| **Amplitude** | Calms or exaggerates the motion |
| **Pose** | Blends toward a pose. **Key a pose** takes a .pose file, your current pose or a frame of an animation. |
| **Noise** | Adds a random wobble to bones, like a tail or a trembling hand |
| **Link** | Joins a bone to a partner's bone, such as two held hands or the hips. Moving one moves the other. Can carry a sound |
| **Look at** | Turns the head toward a spot you move, or a bone it follows. Can follow a partner's bone |
| **Pin** | Holds a bone at a spot, such as a foot on the floor. Pick a partner under **Actor** to keep a hand on their bone. On a hand, **Fingers: Hold** keeps the fingers' grip |
| **Penetration** | For two actors with IVCS bones. **Giving** bends the Penis into a partner's Vagina or Anus and along it; **Follow** also moves the hips to stay in reach. **Receiving** opens it while the Penis is in. **Link back** adds the other side on the partner. It follows the partner's clip and own edits, not their links, pins or looks on a partner. **Sound** plays a sound at the deepest point of each stroke, on this clip; **Timing** moves those hits earlier or later |
| **Copy motion** | Plays chosen bones as another animation moves them. Copied bones ride on the clip's own body, so a hand may land elsewhere. **Frames** picks the stretch to copy; **Fit to clip** speeds it up or slows it down to play once over the clip. |
| **Expression mix** | Faces only. Adds the game's expressions together, with a slider for each. **Face parts** and **Side** pick what it changes. It adds onto the face under it, so start with **Neutral face** for a clean face. |
| **Mouth shapes** | Faces only. Double-click the bar to add a shape (A, E, Ee, O, Oo, closed lips or Rest); each blends into the next over **Blend** frames. **Amount** sets how far one shape goes. Tick **Moves** on a still face. |

**Curves** in the toolbar shows the selected bone's values under the timeline. **Motion** compares before and after the
layers; **Layer** shows the selected layer's keys, and dragging a dot changes that key.

Tick **Weight** in a layer's panel to draw its strength over time on its row: click to add a point, drag it, right-click
to remove it.

Select a layer and press **Pose in Bones window** in its settings (or **Bones** at the right of the controls). Pick
bones and turn or move them; each change keys them at the playhead.

- **Save pose** keeps the pose at the playhead as a .pose file in the pose browser.
- The strip under the Bones window's play controls shows the layer's keys. Click one to go there. With no layer
  selected, **Add layer** adds one.
- **Tween**, **Push / pull** and **Relax** (offset and pose layers) key the selected bones from the layer's keys before
  and after the playhead.
- **View** picks which bones show **On character**, and has **Every bone**, **Mirror view** and **Onion skins**.
- **View** > **Paths** draws the selected bones' paths over the frames around the playhead.
- Knees and elbows bend only forward. **Bend** turns one, on a pin or while dragging.

<!-- SCREENSHOT: images/plugin/bones-window.png | The Bones window with the body map, an arm selected and the rotation ball -->

**Motion keys:** the small ticks along the bottom of the clip band are key poses of the motion. Click one to go there and
open the **Motion keys** layer. Its row shows the motion's key poses, and each bone's row shows that bone's keys. Pose a
key like any other key. Drag a key pose, or one bone's key, to retime the motion around it. Delete a key to smooth
through the gap. **Add key at the playhead** in the layer menu adds a key pose. **Detail** sets how closely the keys
follow the motion. Mute the layer to see the original motion.

<!-- SCREENSHOT: Motion keys layer with markers -->

**Start from scratch:** right-click the clip band and choose **Still pose**. That frame holds for the whole clip, and a
new Pose layer is selected for your keys. **Ctrl+Z** brings the clip's motion back.

## Preview

In GPose, **Preview** plays the edited animation on your character without saving. **Live** shows bone layer changes
as you make them. Drag the gizmo on a bone to move it, and the ball in the Bones window to turn it. **IK** is on by
default: turning a hand, foot or the head keeps the joints that follow in a natural range, and a move bends the bones above it to follow.

While the Bones window is open, **Space** and the arrows also work after a click on the character.
The info icon in the Timeline's title bar lists every key.

## Edit the motion in Blender

1. Press **Send motion to Blender** in the dock's **Blender** tab.
2. Edit the action in Blender.
3. **Get motion from Blender** in the same tab brings it back as the animation's motion. Save as usual.

## Actors and partners

The **+** on the dock spawns a GPose partner with its own collection, Glamourer design and Customize+ profile.

Click an actor to edit its half of the animation. The dock and panels stay as they are. **Live**, **Preview**, **Play** and **Pause** act on every actor at once.

Right-click a layer and pick **Duplicate to** to copy it to another actor's clip, or **Sync with** to keep both copies the same. A synced layer has a green-tinted outline. **Stop syncing** ends it.

**Save state** next to the **+** saves the scene to a file: the partners, what each plays, the open clips with unsaved edits and the playhead. **Load state** brings it back in GPose. A load stops if a clip's mod is no longer in its actor's collection.

After a reload or a crash, the Timeline asks once to **Restore** your last state: every actor's unsaved edits come back together, as with **Load state**.

## Free camera

**Free camera** on the Timeline, or `/ie cam` anywhere, flies the camera with **W A S D**, **E** and **Q**. Space plays or pauses the Timeline. Outside GPose your character stays put, but skills and targeting still work on keys the camera doesn't use.

## Save

Press **Save**, pick **New mod**, **In place** or **New option** under **Save to** and press **Save** again. **Undo last save** puts it back. **New option** adds the animation as an option to the mod it comes from, or puts it into one of that mod's options; name the option before saving. Pick **New group** to put the new option in a new group of its own.

**Expressions to** picks where copied expressions and lip sync go: **This mod** adds them to the mod with an **Expressions and lip sync** group (On, Off) in Penumbra, or pick your expression library. Untick it to keep them as last saved, which makes a save with lip sync much quicker; it stays on if you changed them since. **Sounds to** and **Effects to** do the same for new sounds and effects, and sounds and effects from your libraries are copied into the mod too.

With a partner's clip open too, **Save** saves every actor into one mod, each into an option of its own that's turned on in that actor's collection. Untick the ones to leave out.

Tick **All races** in the same window to save a copy for every race's file, built for that race. It works on unarmed emotes and idles.

An animation saved with sounds or effects gets a choice to play it without them: a **Sounds and effects** group (On, Off) in Penumbra, or an option ending in **(no sounds)** next to its own. Turn sounds back on to save it again.

Saved cuts, lengths and bone layers stay editable for 7 days (see **Keep for** in [Settings](Settings)): press
**Edit again** when you reopen the animation.
