Press **Save** at the bottom of the [Timeline](Editing-the-Timeline), choose where the animation goes, and press
**Save** again. Nothing is written before that.

<!-- SCREENSHOT: images/plugin/timeline-save.png | The Timeline's Save window with Save to, Expressions to, Sounds to and All races -->

| Save to | What it does |
|---|---|
| **New mod** | Makes a new mod under the **Mod name** you type |
| **In place** | Replaces the animation in the mod it comes from |
| **New option** | Adds the animation as an option to the mod it comes from, or puts it into one of that mod's options. Name the option before saving. Pick **New group** in the option list to put the new option in a new group of its own. |
| **Library** | For a face: saves it into an expression library under a **Face name** |

**Undo last save** puts it back. Older saves can be undone in the **History** tab ([Backups and undo](Backups-and-Undo)).

## Sounds, effects and faces

**Expressions to** picks where copied expressions and lip sync go: **This mod** adds them to the mod with an **Expressions and lip sync** group (On, Off) in Penumbra, a face from your own library included, or pick your expression library. Untick it to keep them as last saved, which makes a save with lip sync much quicker; it stays on if you changed them since. **Sounds to** and **Effects to** do the same for new sounds and effects, and sounds and effects from your libraries are copied into the mod too.

An animation saved with sounds or effects gets a choice to play it without them: a **Sounds and effects** group (On, Off) in Penumbra, or an option ending in **(no sounds)** next to its own. Turn sounds back on to save it again.

## Every actor and every race

With a partner's clip open too, **Save** saves every actor into one mod, each into an option of its own that's turned on in that actor's collection. Untick the ones to leave out.

Tick **All races** in the same window to save a copy for every race's file, built for that race. It works on unarmed emotes and idles.

## Skeleton

**Skeleton** next to **Save** picks the skeleton the animation is written for. **Keep its own** leaves it as it is.
**Repair onto** a standard skeleton (the game's, IVCS or IVCS + YAS) makes an animation made for another skeleton play
right for other players.

## Edit again

Saved cuts, lengths and bone layers stay editable for 7 days (see **Keep for** in [Settings](Settings)): press
**Edit again** when you reopen the animation.

## Good to know

- A sound file other animations also use asks whether to change it **Everywhere** or **Only here**.
- Warnings above the footer name what a save would leave out, such as a bone the skeleton doesn't have.
- **Edit again** is also on the save's row in the **History** tab.
- Some emotes, such as Dote, play another file without a target. Saving one also saves the other, unless you changed its timing. Load **Dote (no target)** to edit it on its own.
