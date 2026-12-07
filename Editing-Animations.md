The main window's **Animations** button opens the Timeline. Every animation tool is in the
[Timeline window](Editing-the-Timeline).

<!-- SCREENSHOT: images/plugin/animations-list.png | The Timeline's start page with an emote under Playing now -->

## Open an animation

Play it in game, then click it at the top of the Timeline's **Animations** tab.

In GPose, the Timeline window can also load any animation onto your GPose character (**Load an animation**): emotes, dances, idles, sits, bed poses by number, running, sprinting, jumping, side steps, turning, expressions, or anything else the game has.

The **+** next to **Actor** in the Timeline's dock spawns a second character in GPose from a preset: its collection, Glamourer design and Customize+ profile.

Target a partner in GPose and the Timeline shows its own clip; both clips play on one playhead.

## Fix an animation

All of these happen in the Timeline window and are written when you press **Save**.

| To | Do this |
|---|---|
| Use a saved LivePose pose | **Add layer** > **Offset layer** > **From a .livepose file** |
| Let physics move hair, skirts or tails | Untick those bones under **Bones kept** > **Edit** in the side panel |
| Make it play right for other players | Pick a standard skeleton in **Repair onto** next to Save |
| Ease into a loop smoothly | **Make wind-up** in the loop's row menu at the top of the **Animations** tab |
| Fix joints that bend, twist or stretch too far | **Add layer** > **Fix layer** > **Natural joints** |
| Move hands out of the body and out of each other | **Add layer** > **Fix layer** > **Fix clipping** |

The side panel's **Source** must show the skeleton the animation was made for. If it can't find one, turn on
**Read my installed mods** in [Settings](Settings) and press **Rebuild skeleton library** after installing or
changing skeleton mods.

On expressions such as /smile, **Bones kept** lists the face bones: untick them there.

## Undo

**Undo last save** in the Timeline window, or **Undo** in the plugin window's **History** tab for older edits ([how long](Backups-and-Undo)).
