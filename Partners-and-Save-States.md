The [Timeline](Editing-the-Timeline) edits paired animations with GPose partners. Each actor plays its own clip on one
playhead, and you can save them all into one mod.

<img src="images/plugin/timeline-actors.png" alt="The Timeline dock's Actor list with your character and a partner, and the + popup with the saved presets and New preset" width="265">

## Add a partner

1. In GPose, press the **+** next to **Actor** in the dock.
2. Pick a preset to spawn it, or make one with **New preset**: a **Name**, a Penumbra **Collection**, a Glamourer
   **Design** and a Customize+ **Profile**.
3. Click an actor to edit its half of the animation. The dock and panels stay as they are. **Live**, **Preview**, **Play** and **Pause** act on every actor at once.

Right-click a partner to **Move to you** or **Despawn** it. The eye hides or shows it. Right-click a preset to edit or
delete it.

Right-click any actor, you included, and pick a race under **Load as different race**: its unarmed emotes and idles then
load from that race's files, fitted to the actor's body. **Own race** goes back.

## Work on both

- Right-click a layer and pick **Duplicate to** to copy it to another actor's clip, or **Sync with** to keep both copies the same. A synced layer has a green-tinted outline. **Stop syncing** ends it.
- Actors whose clips have the same length and cuts stay in step: a cut, length, speed or blend on one happens on all of
  them, and so does its undo. A chain after **Clip** on the clip band shows the link; **Unlink timing** in the clip menu ends it.
- **Link**, **Pin**, **Look at** and **Penetration** layers can reach a partner's bones ([Bone layers](Bone-Layers#with-a-partner)).
- You can paste copied events into a partner's timeline.
- With Slappy & Grabby loaded, **Slappy** on the toolbar pairs actors for its DPS: pick a **Giver**, a **Receiver** and a **Spot**, then **Add**.
- With a partner's clip open too, **Save** saves every actor
  ([Saving animations](Saving-Animations#every-actor-and-every-race)).

## Save states

**Save state** next to the **+** saves the scene to a file: the partners, what each plays, the open clips with unsaved edits and the playhead. **Load state** brings it back in GPose. A load stops if a partner's preset is gone, or a clip's mod is missing or has changed since.

After a reload or a crash, the Timeline asks once to **Restore** your last state: every actor's unsaved edits come back together. Partners come back in GPose only.

## Good to know

- Loading a state over unsaved edits asks first, since those edits would be lost.
- **Load state** works in GPose only.
