Bone layers change the motion without Blender. Click the **Add layer** row under the layers in the
[Timeline](Editing-the-Timeline), or right-click the layer rows, and pick one.

<img src="images/plugin/bone-layers.png" alt="The Timeline with three bone layers under the lanes: Motion keys, an Offset layer selected with its keys, and a Pin, with the Offset settings in the side panel" width="900">

Layers apply from top to bottom, each on the motion the layers above it made. Drag a layer up or down to change the order.

## Posing and keys

| Layer | What it does |
|---|---|
| **Pose** | Blends toward a pose. **Key a pose** in the [Bones window](The-Bones-Window#poses) takes a .pose file, your current pose or a frame of an animation. |
| **Offset** | Turns, moves or scales bones by keys you set. **Key range** > **Near keys** changes only the frames within **Reach** of each key. **From a .livepose file** starts one from a saved LivePose pose. |
| **Look at** | Turns the head toward a spot you move, or a bone it follows. Can follow a partner's bone. |
| **Hand shape** | Sets the fingers to a hand shape. **Curl** and **Spread** change it, and **Save hand as shape** keeps your own. |
| **Pin** | Holds a bone at a spot, such as a foot on the floor. Pick a partner under **Actor** to keep a hand on their bone. On a hand, **Fingers: Hold** keeps the fingers' grip. **Pin feet** plants both feet. |
| **Balance** | Keeps the body's weight over the feet |
| **Motion keys** | The motion's own key poses, to edit like any other keys (see below) |

## Changing the motion

| Layer | What it does |
|---|---|
| **Amplitude** | Calms or exaggerates the motion |
| **Smooth motion** | Evens out sudden movements |
| **Swing** | Swings bones back and forth, with a direction, tilt and twist |
| **Noise** | Adds a random wobble to bones, like a tail or a trembling hand |
| **Jiggle** | Makes breasts, butt and belly bounce as the body moves. Tick each part and set its strength; **Settle** sets how soon the bounce dies down |
| **Tail** | Makes the tail trail the body's motion and swing on when it stops. **Trail** sets how far it lags; **Settle** sets how soon the swing dies down |
| **Repeat** | Repeats a section of the motion: **From**, **To** and how many times it **Plays** |
| **Idle motion** | Adds breathing and weight shift from another animation, such as an idle |
| **Copy motion** | Plays chosen bones as another animation moves them. Copied bones ride on the clip's own body, so a hand may land elsewhere. **Frames** picks the stretch to copy; **Fit to clip** speeds it up or slows it down to play once over the clip. |
| **Symmetry** | Mirrors one side's motion onto the other |

## With a partner

| Layer | What it does |
|---|---|
| **Link** | Joins a bone to a partner's bone, such as two held hands or the hips. Moving one moves the other. |
| **Penetration** | For two actors with IVCS bones. **Giving** bends the Penis into a partner's Vagina or Anus and along it; **Follow** also moves the hips to stay in reach. **Receiving** opens it while the Penis is in. **Link back** adds the other side on the partner. It follows the partner's clip and own edits, not their links, pins or looks on a partner. **Sound** plays a sound at the deepest point of each stroke, on this clip; **Timing** moves those hits earlier or later |
| **Impact** | Jiggles breasts and butt when your own hands or a partner's hands, hips, thighs or genitals hit them. Tick the areas and what hits them; **Tilt**, **Push**, **Wobble** and **Settle** shape the bounce. A tick on the bar marks each hit; **Sound** plays a sound at each one |

Faces have layers of their own: [Faces and lip sync](Timeline-Faces-and-Lip-Sync#build-a-face).

## Fix layers

**Add layer** > **Fix layer** repairs the motion:

| Fix | What it does |
|---|---|
| **Match startup to loop** | Blends the end of a startup into the loop frame that plays next |
| **Close loop** | Blends the end of a loop into its start. **Smooth seam** rebuilds the frames at the seam. |
| **Smooth jitter** | Reduces small shakes and brief twists, keeping sharp movements |
| **Reset to root** | Returns the character to its root position and facing |
| **Natural joints** | Brings joints that bend, twist or stretch too far back into a natural range. **Helpers** puts the shoulder and elbow helper bones back on their joints. |
| **Fix clipping** | Moves hands and forearms out of the body and away from each other. Pick a **Partner** to keep them out of the partner's body too. **Measure again** after changing outfit or body. |

**Natural joints** and **Fix clipping** mark the frames they changed on their row. Hover a mark to see what it fixed.

## Every layer

- Each layer has **Starts**, **Ends**, **Fade in** and **Fade out**, and a strength slider. Ctrl+click a slider to type.
- **Changes** picks whether it turns, moves or scales bones.
- Tick **Weight** in a layer's panel to draw its strength over time on its row: click to add a point, drag it, right-click
  to remove it.
- Right-click a layer to turn it off, duplicate or copy it, or move it with **Apply earlier** and **Apply later**.
  **Duplicate to** and **Sync with** copy it to a partner ([Partners](Partners-and-Save-States)).
- Right-click the layer rows and pick **Save layers as preset** to keep them, or **Save layer as preset** on one layer.
  **Load preset** adds them to any animation, each over the same part of it. **Delete preset** removes one.
- **Apply preset to a mod** in the same menu saves a preset into several of a mod's animations at once: tick them and press
  **Apply to N animations**. **Undo all** puts the files back.
- To pose a layer's bones, press **Pose in Bones window**: [The Bones window](The-Bones-Window).

## Keys

- With keys selected, **S** scales their timing around the playhead, **Ctrl+D** copies them to the playhead, and
  right-click offers **Reverse timing**.
- **Alt+Left** and **Alt+Right** nudge keys or a layer.
- **Between keys** in a layer's panel sets how keys ease into each other. **Flow** moves through them without stopping.

**Curves** in the toolbar shows the selected bone's values under the timeline. **Motion** compares before and after the
layers; **Layer** shows the selected layer's keys, and dragging a dot changes that key.

## Motion keys

The small ticks along the bottom of the clip band are key poses of the motion. Click one to go there and
open the **Motion keys** layer. Its row shows the motion's key poses, and each bone's row shows that bone's keys. Pose a
key like any other key. Drag a key pose, or one bone's key, to retime the motion around it. Delete a key to smooth
through the gap. **Add key at the playhead** in the layer menu adds a key pose. **Detail** sets how closely the keys
follow the motion. Turn the layer off to see the original motion.

<img src="images/plugin/motion-keys.png" alt="The Motion keys layer: its key poses line up with the ticks on the clip band, and each bone row shows that bone's keys" width="700">
