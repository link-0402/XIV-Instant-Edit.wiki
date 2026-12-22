The main window's **Animations** button opens the Timeline. Every animation tool is in the
[Timeline window](Editing-the-Timeline).

<img src="images/plugin/animations-list.png" alt="The Timeline dock: the playing animation at the top, then the search and the Emotes list with loop marks" width="244">

## Open an animation

Play it in game, then click it at the top of the Timeline's **Animations** tab.

In GPose, the Timeline window can also load any animation onto your GPose character (**Load an animation**): emotes, dances, idles, sits, bed poses by number, running, sprinting, jumping, side steps, turning, expressions, or anything else the game has.

- Pick a group (**Emotes**, **Dances**, **Idles**, **Ground sits**, **Chair sits**, **Lying**, **Movement**,
  **Expressions** or **Other**), or search them all.
- A loop mark shows which animations loop.
- Tick **Append** to add the animation you click to the end of the open one instead. Expressions and movement can't be added.
- Some animations need a weapon, a mount or another race; the Timeline says so when one doesn't start.

The **+** next to **Actor** in the Timeline's dock spawns a second character in GPose from a preset: its collection, Glamourer design and Customize+ profile.

Target a partner in GPose and the Timeline shows its own clip; both clips play on one playhead
([Partners](Partners-and-Save-States)).

## Fix an animation

All of these happen in the Timeline window and are written when you press **Save**.

| To | Do this |
|---|---|
| Use a saved LivePose pose | **Add layer** > **Offset layer** > **From a .livepose file** |
| Let physics move hair, skirts or tails | Untick those bones on the **Kept** page of the [Bones window](The-Bones-Window) |
| Make it play right for other players | Pick **Repair onto** a standard skeleton under **Skeleton** next to Save |
| Ease into a loop smoothly | **Make wind-up** in the loop's row menu at the top of the **Animations** tab |
| Swap left and right | Right-click the **Clip** band > **Mirror animation**, or **Mirror with partners** for everyone |
| Close a loop that jumps | **Add layer** > **Fix layer** > **Close loop** |
| Keep an effect or sound looping | **Keep it looping** in the note that offers it |
| Fix joints that bend, twist or stretch too far | **Add layer** > **Fix layer** > **Natural joints** |
| Move hands out of the body and out of each other | **Add layer** > **Fix layer** > **Fix clipping** |

Every fix layer is on [Bone layers](Bone-Layers#fix-layers).

Instant Edit reads an animation on the skeleton it was made for. A warning icon under **Playing now** means it found
none: turn on **Read my installed mods** in [Settings](Settings) and press **Rebuild skeleton library** after installing or
changing skeleton mods.

On expressions such as /smile, the **Kept** page of the Bones window lists the face bones: untick them there.

## Undo

**Undo last save** in the Timeline window, or **Undo** in the plugin window's **History** tab for older edits ([how long](Backups-and-Undo)).
