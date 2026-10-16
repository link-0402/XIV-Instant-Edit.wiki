The **Animations** tab lists what your character plays. Every animation tool lives in the
[Timeline window](Editing-the-Timeline).

<!-- SCREENSHOT: images/plugin/animations-list.png | The Animations tab with an emote under Playing now and the Timeline section with Open timeline -->

## Open an animation

1. Play it in game. It shows up under **Playing now**. Click it.
2. Press **Open timeline**.

In GPose, the Timeline window can also load any animation onto your GPose character (**Load an animation**).

## Fix an animation

All of these happen in the Timeline window and are written when you press **Save**.

| To | Do this |
|---|---|
| Bake your LivePose adjustments in | **+ > Offset layer from LivePose** (or **from a .livepose file**) |
| Let physics move hair, skirts or tails | Untick those bones in the **Bones** tab |
| Make it play right for other players | Pick a standard skeleton in **Repair onto** next to Save |

The **Source** tab must show the skeleton the animation was made for. If it can't find one, press
**Rebuild skeleton library** in [Settings](Settings) after installing or changing skeleton mods.

Expressions such as /smile have a **Face** tab instead: bake LivePose face adjustments or untick face bones there.

## Undo

**Undo last save** in the Timeline window, or the **Edits** tab for older edits ([how long](Backups-and-Undo)).
