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

- **Expressions to** picks where copied expressions and lip sync go. **This mod** adds them to the mod, faces from your own
  library included, with an **Expressions and lip sync** group (On, Off) in Penumbra. Or pick your expression library.
- Untick **Expressions to** to keep them as last saved, which makes a save with lip sync much quicker. It stays on if you
  changed them since.
- **Sounds to** and **Effects to** pick where new sounds and effects go. Ones from your libraries are copied into the mod
  too.
- An animation with sounds or effects gets a **No sounds option** tick, on by default. It lets players turn them off, with a
  **Sounds and effects** group (On, Off) in Penumbra, or an option ending in **(no sounds)** next to its own. To save the
  animation again, first turn its sounds back on in Penumbra.

## Every actor and every race

With a partner's clip open too, **Save** saves every actor. Untick the ones to leave out. **New mod** and **New option** put
them in one mod, each in an option of its own that's turned on in that actor's collection. **In place** saves each into
the mod its clip comes from.

Tick **All races** in the same window to save a copy for every race's file, built for that race. It works on unarmed
emotes and idles, and leaves out Lalafell.

## Skeleton

**Skeleton** next to **Save** picks the skeleton the animation is written for. **Keep its own** leaves it as it is.
**Repair onto** a standard skeleton (the game's, IVCS or IVCS + YAS) makes an animation made for another skeleton play
right for other players.

## Edit again

Saved cuts, lengths and bone layers stay editable as long as the saved file is unchanged: press **Edit again** when you
reopen the animation.

## Good to know

- A sound file other animations also use asks whether to change it **Everywhere** or **Only here**.
- Warnings above the footer name what a save would leave out, such as a bone the skeleton doesn't have.
- **Edit again** is also on the save's row in the **History** tab.
- Some emotes, such as Dote, play another file without a target. Saving one also saves the other, unless you changed its timing. Load **Dote (no target)** to edit it on its own.
