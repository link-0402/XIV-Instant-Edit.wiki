The **Bones** window poses the bones of the selected [bone layer](Bone-Layers). Select a layer and press
**Pose in Bones window** in its settings (or **Bones** at the right of the controls). Pick
bones and turn or move them; each change keys them at the playhead.

<img src="images/plugin/bones-window.png" alt="The Bones window with the body map, the left arm selected and the rotation ball" width="800">

1. Pick bones on the **Map**, in **All bones**, or with **Select** (spine, arms, fingers, legs, tail, hair and more).
   Ctrl+click adds or removes a bone, and Shift+click takes a bone and everything below it.
2. Turn them with the ball, or drag the gizmo on your character with **Live** on.
3. Each change keys the bones at the playhead. Move the playhead and pose again for the next key.

## Posing

- The strip under the Bones window's play controls shows the layer's keys. Click one to go there. With no layer
  selected, **Add layer** adds one.
- The ball turns bones around their own **Bone axes** or the **Character axes**. Hold **Shift** for finer steps.
- **IK** under **Gizmo** is on by default: turning a hand, foot or the head keeps the joints that follow in a natural
  range, and a move bends the bones above it to follow.
- With **IK** on the hips, the bones ticked under **Hold** stay put while you move or turn the hips. A turn takes the
  whole body with it.
- Knees and elbows bend only forward. **Bend** turns one, on a pin or while dragging.
- **Tween**, **Push / pull** and **Relax** (offset and pose layers) key the selected bones from the layer's keys before
  and after the playhead.
- **Copy pose**, **Paste pose**, **Paste mirrored** and **Mirror** copy a pose between keys and sides. **Reset to rest**
  puts the selected bones back.
- On a Pin layer, **Pin selected** and **Pin here** pin the selected bones.

## View

- **View** > **Bone overlay** picks which bones show on your character: **Off**, **Selected** or **All**. **View** also
  has **Onion skins** and, on the **Map**, **Every bone** and **Mirror view**.
- **View** > **Paths** draws the selected bones' paths over the frames around the playhead.

## Poses

**Key a pose** on a Pose layer keys a whole pose at the playhead, from a **Pose file**, your **Character pose**, a
**Frame of an animation**, or the **Loop's first frame, at the end**. Pick **Whole body** or **Selected bones**.
**Move bones** also keys where the bones are, and **Feet on the ground** keeps the feet on the floor.

**Pose browser**, next to **Key a pose**, shows your .pose files, including folders from Anamnesis, Ktisis or Brio:

- Click a pose to key it at the playhead. Click another to replace it.
- Search them, or sort them by newest or by name. **Add folder** adds a folder of your own.
- Right-click a pose to move it to the Recycle Bin, or an added folder to take it off the list.
- **Save pose** opens it to keep the pose at the playhead: open a folder, type a name next to **Save pose here** and press
  **Save**.

## Bones kept

The **Kept** page lists the bones the animation keeps when you save. Untick any to leave them out, such as hair, so
physics moves them. **Keep only** keeps the bones of a standard skeleton.

On expressions such as /smile, **Kept** lists the face bones: untick them there.

## Good to know

- While the Bones window is open, **Space** and the arrows also work after a click on the character.
- **Ctrl+Z** and **Ctrl+Y** undo and redo here too.
- A prop's view has only **All bones**.
