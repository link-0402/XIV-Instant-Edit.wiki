The **Timeline** window edits one animation like a video editor: its length, the sounds, faces, effects and props
it plays, and how it moves. Open it with the main window's **Animations** button, or in GPose with the small Instant Edit icon at the top left.

<!-- SCREENSHOT: images/plugin/timeline-window.png | The Timeline window with an emote open: lanes with events, a bone layer row, the side panel and the save footer -->

## Basics

- Drag events to move them, drag their edges to resize. Double-click a lane to add to it. Right-click for more.
- Type a new **Length** in the side panel with nothing selected, or drag the end of the ruler.
- **Add** adds an **Expression**, **Lip sync**, **Sound**, **Effect**, **Prop** or a bone layer. **Import file** adds
  your own .wav, .ogg, .scd or .avfx.
- Faces from different expression sets can share a timeline. Saving copies them into your **Instant Edit Expressions**
  library, for your race and face. **From** in the face picker shows one mod's faces, or the game's.
- A moving face has a **Speed** in the side panel, like 50 for half speed.
- The side panel shows what you select. With nothing selected, or after a click on the Motion lane's name, it shows the
  clip: **Source**, **Length** and **Bones kept** (**Edit** to untick bones).
- The menu bar has **Animation**, **Edit** (Undo, Redo and the selection's right-click items), **Add**, **View** and **Help**.
- Notes show on one line under the controls. **+N notes** lists them all; a dismissed note comes back when it changes.

## Cut and loop

- Picked keys: **S** scales their timing about the playhead, **Ctrl+D** copies them to the playhead, and right-click
  has **Reverse timing**.
- Press **C** to cut the motion at the playhead. Select a part to **Remove part**; the parts blend into each other.
- Pick **Play it again** under **Longer** in the Length popup: a longer clip plays its motion again instead of
  stretching it. **Repeat part** in the clip menu plays a part again in place.
- The clip band's end shows whether a loop starts over cleanly. Add **Close loop** to smooth one that jumps.
- Sounds that play across a cut can be cut with it, so music stays in step.

## Sounds

Select a sound and open **Sound file** in its properties: change the volume, each alternative's **Chance**, add or
replace sounds, and press the speaker to listen in game. If other animations use the same file, Save asks whether
to change it **Everywhere** or **Only here**.

Import your own sounds (wav, ogg or scd) and effects (avfx). They are saved into the mod with the animation.

Sounds can also come from a YouTube link, or from mp3, video and other audio files. The tools for it (yt-dlp and ffmpeg) download once, from Settings or when first needed.

A link layer can carry a sound. The sound starts at the link's **Start** frame, or at the link's position when **End** is empty.

## Effects

Select an effect and use **Look**: tint, size, offset, colours, glow. **Reset look** undoes it.

<!-- SCREENSHOT: images/plugin/timeline-effect-look.png | An effect selected in the Timeline window, its Look section with a tint and a changed colour swatch -->

## Bone layers

Bone layers change the motion without Blender.

| Layer | Does |
|---|---|
| **Offset** | Turns, moves or scales bones by keys you set |
| **Amplitude** | Calms or exaggerates the motion |
| **Pose** | Blends toward a pose. **Key a pose** takes a .pose file, your current pose or a frame of an animation. |
| **Noise** | Adds a random wobble to bones, like a tail or a trembling hand |
| **Link** | Joins a bone to a partner's bone, such as two held hands or the hips. Moving one moves the other. Can carry a sound |
| **Look at** | Turns the head toward a spot you move, or a bone it follows. Can follow a partner's bone |

**View** > **Curves** shows the selected bone's values under the timeline. **Motion** compares before and after the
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
open the **Motion keys** layer. Select bones to see their markers. Its bone rows show the motion's own markers as hollow circles; click one to jump
there. A change to a bone fades out over the next markers, so the edit stays local. **Reach** sets how many markers it
spreads over, and **Detail** how closely they follow the motion. It's a normal Offset layer: mute it to see the
original motion.

<!-- SCREENSHOT: Motion keys layer with markers -->

**Start from scratch:** right-click the clip band and choose **Still pose**. That frame holds for the whole clip, and a
new Pose layer is selected for your keys. **Ctrl+Z** brings the clip's motion back.

## Preview

In GPose, **Preview** plays the edited animation on your character without saving. **Live** shows bone layer changes
as you make them; drag the gizmo on a bone to pose it directly.

## Edit the motion in Blender

1. **Animation** > **Send motion to Blender**.
2. Edit the action in Blender.
3. **Get motion from Blender** brings it back as the animation's motion. Save as usual.

## Actors and partners

The **+** on the dock spawns a GPose partner with its own collection, Glamourer design and Customize+ profile.

Click an actor to edit its half of the animation. The dock and panels stay as they are. **Live**, **Preview**, **Play** and **Pause** act on every actor at once.

## Free camera

**Free camera** on the Timeline, or `/ie cam` anywhere, flies the camera with **W A S D**, **E** or **Space** and **Q**. Outside GPose your character stays put: no moving, weapon, skills or targeting.

## Save

Pick **New mod** or **In place** under **Save to** and press **Save**. **Undo last save** puts it back.

Tick **All races** to save a copy for every race's file, built for that race. It works on unarmed emotes and idles.

Saved cuts, lengths and bone layers stay editable for 7 days (see **Keep for** in [Settings](Settings)): press
**Edit again** when you reopen the animation.
