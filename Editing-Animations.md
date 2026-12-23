The main window's **Animations** button opens the Timeline. Every animation tool is in the
[Timeline window](Editing-the-Timeline).

<img src="images/plugin/animations-list.png" alt="The Timeline dock: the playing animation at the top, then the search and the Emotes list with loop marks" width="244">

## Open an animation

Play it in game, then click it at the top of the Timeline's **Animations** tab.

In GPose, the list below it loads any animation onto your GPose character: emotes, dances, idles, sits, bed poses by
number, running, sprinting, jumping, side steps, turning, expressions, or anything else the game has.

- Pick a group (**Emotes**, **Dances**, **Idles**, **Ground sits**, **Chair sits**, **Lying**, **Movement**,
  **Expressions** or **Other**), or search them all.
- A loop mark shows which animations loop.
- Tick **Append** to add the animation you click to the end of the open one instead. Expressions and movement can't be added.
- Some animations need a weapon, a mount or another race; the Timeline says so when one doesn't start.

To edit an animation for two, target your partner in GPose, or add one with the **+** next to **Actor**:
[Partners](Partners-and-Save-States).

## Fix an animation

All of these happen in the Timeline window and are written when you press **Save**.

| To | Do this |
|---|---|
| Close a loop that jumps | **Add layer** > **Fix layer** > **Close loop** |
| Ease into a loop smoothly | **Make wind-up** in the loop's row menu at the top of the **Animations** tab |
| Move hands out of the body and out of each other | **Add layer** > **Fix layer** > **Fix clipping** |
| Fix joints that bend, twist or stretch too far | **Add layer** > **Fix layer** > **Natural joints** |
| Let physics move hair, skirts or tails | Untick those bones on the **Kept** page of the [Bones window](The-Bones-Window) |
| Make it play right for other players | Pick **Repair onto** a standard skeleton under **Skeleton** next to Save |
| Swap left and right | Right-click the **Clip** band > **Mirror animation**, or **Mirror with partners** for everyone |
| Keep an effect or sound looping | **Keep it looping** in the note that offers it |
| Use a saved LivePose pose | **Add layer** > **Offset layer** > **From a .livepose file** |

Every fix layer is on [Bone layers](Bone-Layers#fix-layers).

## Undo

**Undo last save** in the Timeline window, or **Undo** in the plugin window's **History** tab for older edits ([how long](Backups-and-Undo)).

## Good to know

- Instant Edit reads an animation on the skeleton it was made for. A warning icon on a playing animation means it found
  none: turn on **Read my installed mods** in [Settings](Settings) and press **Rebuild skeleton library** after
  installing or changing skeleton mods.
- On expressions such as /smile, the **Kept** page of the Bones window lists the face bones: untick them there.
