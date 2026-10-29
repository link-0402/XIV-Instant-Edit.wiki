The **Timeline** window edits one animation like a video editor: its length, the sounds, faces, effects and props
it plays, and how it moves. Open it from the **Animations** tab with **Open timeline**.

<!-- SCREENSHOT: images/plugin/timeline-window.png | The Timeline window with an emote open: lanes with events, a bone layer row, the side panel and the save footer -->

## Basics

- Drag events to move them, drag their edges to resize. Double-click a lane to add to it. Right-click for more.
- Type a new **Length**, or drag the end of the ruler.
- **+** adds an **Expression**, **Lip sync**, **Sound**, **Effect**, **Prop** or a bone layer. **Import file** adds
  your own .wav, .ogg, .scd or .avfx.
- The side panel shows the selected item's **Properties**.

## Cut and loop

- Press **C** to cut the motion at the playhead. Select a part to **Remove part**; the parts blend into each other.
- The clip band's end shows whether a loop starts over cleanly. Add **Close loop** to smooth one that jumps.
- Sounds that play across a cut can be cut with it, so music stays in step.

## Sounds

Select a sound and open **Sound file** in its properties: change the volume, each alternative's **Chance**, add or
replace sounds, and press the speaker to listen in game. If other animations use the same file, Save asks whether
to change it **Everywhere** or **Only here**.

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

Select a layer, open the **Bones window** (the figure in the toolbar), pick bones and turn or move them. Each change
keys them at the playhead.

<!-- SCREENSHOT: images/plugin/bones-window.png | The Bones window with the body map, an arm selected and the rotation ball -->

**Motion keys:** the small ticks along the bottom of the clip band are key poses of the motion. Click one to go there and
open the **Motion keys** layer. Select bones to see their markers. Its bone rows show the motion's own markers as hollow circles; click one to jump
there. A change to a bone fades out over the next markers, so the edit stays local. **Reach** sets how many markers it
spreads over, and **Detail** how closely they follow the motion. It's a normal Offset layer: mute it to see the
original motion.

<!-- SCREENSHOT: Motion keys layer with markers -->

## Preview

In GPose, **Preview** plays the edited animation on your character without saving. **Live** shows bone layer changes
as you make them; drag the gizmo on a bone to pose it directly.

## Edit the motion in Blender

1. The Blender button in the toolbar: **Send motion to Blender**.
2. Edit the action in Blender.
3. **Motion from Blender** brings it back as the animation's motion. Save as usual.

## Save

Pick **Create new mod** or **Replace in-place** and press **Save**. **Undo last save** puts it back.

Saved cuts, lengths and bone layers stay editable for 7 days (see **Keep for** in [Settings](Settings)): press
**Edit again** when you reopen the animation.
