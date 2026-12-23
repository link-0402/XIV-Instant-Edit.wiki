Cuts split the clip's motion into parts you can remove, repeat, move or play at another speed. The cut tools are in the
right-click menu of the **Clip** band, the top row of the [Timeline](Editing-the-Timeline).

<img src="images/plugin/timeline-cuts.png" alt="The Clip band cut into three parts with blends between them, the middle part selected and its panel on the right" width="900">

## Cut a part out

1. Move the playhead to where the cut goes. Right-click the clip band and pick **Cut here**.
2. Cut again where the part ends, and select the part.
3. Press **Remove part**. The parts on either side blend into each other.

**Remove from here to the end** and **Remove from the start to here** trim the clip at the playhead in one step.

## Parts

- Drag a part to the right to leave a gap before it. A blend fills the gap. Drag it back to close the gap.
- Shift+drag a part's right edge, or set **Plays over** in its panel, to play only that part slower or faster.
  **Normal speed** sets it back.
- **Repeat part** in the clip menu plays a part again in place. In a part's panel, **Repeat frames** repeats a stretch
  of it and **Remove frames** removes one. Tick **Copy events and keys** to repeat the events and layer keys too.
- **Replace with blend** turns a part into a smooth blend between its neighbours, and **Play its motion** brings it back.
  **B** does the same.
- A blend's **Transition** is **Natural**: feet step, and sitting down or getting up follows the game. **Direct** glides from
  pose to pose. **First step** picks the foot that moves first.
- Sounds that play across a cut can be cut with it, so music stays in step.

## Length

Click the length in the header to type a new one. You can also drag the end of the ruler, or right-click a lane and
pick **Set length here**.

- Under **Longer**, **Stretch the motion** slows it to fill the new length, and **Play it again** repeats it instead.
- **Scale events with length** moves the events on the lanes along with the stretch.
- To play another animation after this one, tick **Append** in the dock's **Animations** tab and click it.
  **Add transition** puts a natural blend between the two.

## Loops

- The clip band's end shows whether a loop starts over cleanly. Add **Close loop** to smooth one that jumps. Its **Smooth seam** rebuilds the frames at the seam.
- **Match startup to loop** blends the end of a startup into the loop that plays after it.
- Both are under **Add layer** > **Fix layer** ([Bone layers](Bone-Layers#fix-layers)).
- When an effect or sound stops before its loop ends, a note offers **Keep it looping**.
- **Make wind-up** in a loop's row menu in the **Animations** tab replaces its startup with a smooth lead-in.
- To trim a motion to a clean loop, pause where the loop should start: the clip band marks the frames with the same pose as
  the playhead. Right-click a mark and pick **Keep only this loop**.

To play one part again and again while you work, Shift+drag over it on the ruler, or press **I** and **O** at its start and
end. **Loop section** in the toolbar turns it on and off, and right-clicking the ruler has more. Nothing is saved.

## Start from scratch

Right-click the clip band and choose **Still pose (start from scratch)**. That frame holds for the whole clip, and a
new Pose layer is selected for your keys. **Ctrl+Z** brings the clip's motion back, and so does the **Still pose**
badge in the header.

## Good to know

- Cuts and lengths can be shared with a partner's clip: [Partners](Partners-and-Save-States#work-on-both).
- Saved cuts and lengths stay editable: see **Edit again** in [Saving animations](Saving-Animations).
