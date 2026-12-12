The **Timeline** window edits one animation like a video editor: its length, the sounds, faces, effects and props
it plays, and how it moves. Open it with the main window's **Animations** button, or in GPose with the small Instant Edit icon at the top left.

<img src="images/plugin/timeline-window.png" alt="The Timeline window with an emote open and the dock hidden: the lanes with events, an offset layer, an effect's settings in the side panel and the save footer" width="900">

## Your first edit

1. Enter GPose and open the Timeline. In its **Animations** tab, pick an emote, such as a dance.
2. Right-click the clip band at the playhead and pick **Cut here**. Select a part and press **Remove part**. The parts
   blend into each other ([Cuts and length](Timeline-Cuts-and-Length)).
3. Right-click the **Sounds** lane where the sound should play, pick **Add sound here** and choose a sound
   ([Sounds](Timeline-Sounds)).
4. Click the **Add layer** row under the layers and pick **Offset layer** > **Offset layer**. Press **Pose in Bones window**
   and turn a bone. Each change keys it at the playhead ([Bone layers](Bone-Layers)).
5. Press **Preview** to play it on your character. Nothing is saved yet.
6. Press **Save**, pick **New mod** under **Save to**, and press **Save** again. **Undo last save** puts it back
   ([Saving animations](Saving-Animations)).

## More on the Timeline

| Page | What it covers |
|---|---|
| [Cuts and length](Timeline-Cuts-and-Length) | Cutting, removing and repeating parts, speed, length and loops |
| [Sounds](Timeline-Sounds) | Adding and changing sounds, volume, your own files, sound libraries |
| [Effects and props](Timeline-Effects-and-Props) | Effects and their look, props and props that bend |
| [Faces and lip sync](Timeline-Faces-and-Lip-Sync) | Expressions, expression mixes, mouth shapes and lips that follow a sound |
| [Bone layers](Bone-Layers) | Every layer that changes the motion, and the fix layers |
| [The Bones window](The-Bones-Window) | Posing bones, IK, pins, the pose browser and the bones an animation keeps |
| [Partners](Partners-and-Save-States) | GPose partners, paired animations and save states |
| [Saving animations](Saving-Animations) | Where a save goes, every race, sounds and faces, **Edit again** |
| [Timeline shortcuts](Timeline-Shortcuts) | Every key |

## The window

| Part | What's there |
|---|---|
| **Dock** (left) | The **Animations** tab: what plays now and **Load an animation**. The **Blender** tab. Under **Actor**: your character, partners, **+**, **Save state** and **Load state**. |
| **Header** | The **Live** and **Preview** switches, the clip's name, and the frame and length. Click the length to change it. |
| **Toolbar** | Undo, redo, play, **Speed**, **Scale events**, **Curves**, **Free camera**, **Slappy** ([with Slappy & Grabby](Partners-and-Save-States#work-on-both)) and **Bones** |
| **Lanes** | The **Clip** band, then **Motion**, **Expressions**, **Lip sync**, **Sounds**, **Effects** and **Props**, then the bone layers |
| **Side panel** | The settings of the selected layer, event or cut |
| **Footer** | **Skeleton**, **Save** and **Undo last save** |

## Basics

- Drag events to move them, and drag their edges to resize them. Double-click a lane to add an event, or right-click
  for more options.
- Right-click an empty spot on a lane to add an expression, lip sync, sound, effect or prop. The **Add layer** row under
  the layers adds a bone layer. **Import file** adds your own .wav, .ogg, .scd or .avfx.
- A duplicated or pasted sound or effect follows its original: change the original and the copies change too. **Choose**
  on any of them swaps the file for all. **Unlink** on a copy edits it on its own.
- You can also paste copied events into another actor's timeline, such as a partner's.
- The side panel shows what you select. With nothing selected, it says what you can pick.
- Notes show on one line under the controls. **+N notes** lists them all; a dismissed note comes back when it changes.
- **Ctrl+Z** and **Ctrl+Y** undo and redo. The info icon in the Timeline's title bar lists every key.

## Preview

In GPose, **Preview** plays the edited animation on your character without saving. **Live** shows bone layer changes
as you make them. Drag the gizmo on a bone to move it, and the ball in the Bones window to turn it. **IK** is on by
default: turning a hand, foot or the head keeps the joints that follow in a natural range, and a move bends the bones above it to follow.

While the Bones window is open, **Space** and the arrows also work after a click on the character.
The play controls and **Speed** in the toolbar work once **Preview** has built the animation.

## Edit the motion in Blender

1. Press **Send motion to Blender** in the dock's **Blender** tab.
2. Edit the action in Blender.
3. **Get motion from Blender** in the same tab brings it back as the animation's motion. Save as usual.

## Free camera

**Free camera** on the Timeline, or `/ie cam` anywhere, flies the camera with **W A S D**, **E** and **Q**. Space plays or pauses the Timeline. Outside GPose your character stays put, but skills and targeting still work on keys the camera doesn't use.

Drag to look around, scroll to change the speed, and hold **Shift** to fly faster. Outside GPose, **Esc** stops it.
