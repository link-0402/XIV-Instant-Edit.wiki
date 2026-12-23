Effects play from the **Effects** lane of the [Timeline](Editing-the-Timeline), and props come and go on the **Props**
lane. Both can come from any mod or the game.

## Effects

1. Right-click the **Effects** lane and pick **Add effect here**.
2. Pick an effect, or press **Import file** for your own `.avfx`. Textures and sounds next to it come along.
3. Select it to change where it sits and how it looks.

<img src="images/plugin/timeline-effect-look.png" alt="An effect selected in the Timeline, its Look section with a tint and a changed colour swatch" width="900">

| Section | Settings |
|---|---|
| **Placement** | **Move**, **Rotation**, **Size** and **Stops at**. **Reset place** puts it back. |
| **Look** | **Tint**, **Colours**, **Hue**, **Saturation**, **Glow**, **Opacity** and **Light range**, as far as the effect has them. **Reset look** puts it back. |

Look changes go into a copy of the effect.

In GPose, a selected VFX effect that starts at the character, not on a bone, shows a gizmo: drag it to move the effect. While the preview plays, its moves show without pressing Preview again.

## Props

1. Right-click the **Props** lane and pick **Add prop here**.
2. Pick **Game props**, or **From a mod** and a mod. **From a mod** also lists rings, accessories and other gear.
3. For a game prop, **Prop animation** picks how it moves: **Same as its emote**, **None (prop stays still)** or another
   animation.

Select a prop for its **Placement**: **Attach** (drawn, stowed, in use and more), **Bone**, **Move**, **Rotation** and
**Size**. Tick **Only this animation** so other emotes with the same kind of prop keep their place. In GPose you can also drag
the gizmo on your character: **Gizmo** switches between **Move** and **Rotate**.

## Props that bend

Items marked **bends** follow the animation. A prop that bends gets a row under its actor. Click it to animate the prop: it follows you, starts still or starts
from its saved motion, with layers on top. Its changes show in **Preview**.

- **Animate this prop** in the prop's panel opens the same row.
- A prop takes Pose, Offset, Motion keys, Swing, Noise, Smooth motion and Link layers ([Bone layers](Bone-Layers)).
- The prop's motion is saved with your clip.

## Good to know

- Props and their motion show in **Preview**, not in **Live**.
- **Effects to** in the Save window picks where new effects go: [Saving animations](Saving-Animations).
- To keep imported effects in a library, tick **Effects** on a mod under **Libraries** in [Settings](Settings), then pick
  it in the picker's **Save to**.
