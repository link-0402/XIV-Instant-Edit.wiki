# Editing animations

The **Animations** tab changes character animations (emotes, idles, walks) without leaving the game. It can:

- **Bake your LivePose adjustments** into an animation, so the pose you set becomes part of it.
- **Stop an animation from moving some bones**, handing them back to physics (hair, cloth, tails).
- **Repair an animation's skeleton**, so it plays correctly for other players and sync plugins, whatever skeleton
  mod you use.

Every edit can be undone. To look at an animation in Blender instead, see [Animations in Blender](Animations-in-Blender).

## Before you start

- Baking pose adjustments needs the **LivePose** plugin. The other tools don't.
- Instant Edit matches each animation to the skeleton it was made for, using a **skeleton library** built from
  your mods. It's built the first time you need it and saved in the cache folder. **After installing, updating or
  removing skeleton mods, press Rebuild skeleton library** in [Settings > Cache](Settings#cache).

## Step 1: Pick the animation

1. Open the **Animations** tab.
2. Play the animation on your character: an emote, your idle, or walk around (outside combat).
3. It appears in the list at the top under **Playing now**, with the mod it comes from and its file. Animations you
   played earlier stay listed under **Played recently**.
4. Click it to select it.

<!-- SCREENSHOT: images/plugin/animations-list.png | The Animations tab with an emote under Playing now and the tool tabs below -->

Many animations have a **startup** (the part that leads into the loop). It's listed with the animation and can be
selected on its own.

## Step 2: Check the source

The **Source** tab shows the animation's file, your live skeleton, and the skeleton the animation was made for.
If several skeletons fit, pick the right one here. If none is found, rebuild the skeleton library in Settings.

## Step 3: Choose an edit

### Bake LivePose adjustments

Use this when you've adjusted bones in LivePose (for example fixed a hand clipping through your hip) and want the
animation to always look like that.

1. Adjust the bones in LivePose while the animation plays.
2. Open the **LivePose** tab. Press **Refresh offsets** if you changed something in LivePose since.
3. Tick the bones to bake, and for each whether to bake its position, rotation and scale.
4. Optional: tick **Include startup in rebake** to change the startup too.
5. Choose where the result goes (see [Step 4](#step-4-choose-where-the-result-goes)).
6. Press **Rebake with LivePose**.

The adjustments become part of the animation and are cleared from your live pose, so they don't apply twice.
**Clear all offsets** removes every LivePose adjustment from your character, and **Reapply offsets** puts them
back.

<!-- SCREENSHOT: images/plugin/animations-livepose.png | The LivePose tab with adjusted bones ticked -->

### Give bones back to physics

Use this when an animation locks bones that should move freely, such as hair, skirts or a tail.

1. Open the **Animated bones** tab. It lists every bone the animation moves.
2. **Untick** the bones the animation should stop moving. The filter box and **Tick matching** / **Untick
   matching** help with long lists.
3. **Keep only** unticks every bone outside a standard set in one click: **Vanilla**, **IVCS** or **IVCS + YAS**.
4. Choose where the result goes and press **Rebake without unticked bones**.

### Repair the skeleton

Use this when an animation was made for a big custom skeleton and looks broken for other players or in sync
plugins.

1. Open the **Skeleton repair** tab.
2. Under **Repair onto**, pick the standard skeleton: **Vanilla** (the game's own), **IVCS** or **IVCS + YAS**.
   Instant Edit starts with the smallest one that has every bone you left ticked. A greyed-out choice means that
   skeleton isn't in your skeleton library; hover it for details.
3. **Result** shows how many of the animated bones are kept. Choose where the result goes and press
   **Repair skeleton**.

Only the bones the animation moves are written, at the positions other players' skeletons expect. Bones the
chosen skeleton doesn't have are left out. Tip: use **Keep only** in **Animated bones** first, then repair, to trim
an oversized animation.

## Step 4: Choose where the result goes

Each tool ends with the same choice:

- **Create new mod**: the edited animation goes into a new mod with the **Mod name** you enter. The original stays
  untouched.
- **Replace in-place**: overwrites the animation in the mod it comes from.

Animations straight from the game files always need **Create new mod**.

## Undo

Every edit is recorded for a week.

- **Undo last edit** reverts the last edit's files and restores the live offsets it cleared.
- The **Recent edits** tab lists older edits with their own undo buttons. If the game closed in the middle of an
  edit, the tab shows a count, such as **Recent edits (1)**: open it and undo that edit to clean up.

<!-- SCREENSHOT: images/plugin/animations-recent-edits.png | The Recent edits tab with a completed bake and its undo button -->
