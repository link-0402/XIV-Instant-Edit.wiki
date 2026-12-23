Export a model at every size from [Magic Fit's](https://github.com/link-0402/MagicFit/wiki/Auto-Resize) **Auto Resize** panel. Each
size becomes an option of one group, so the wearer picks their size in Penumbra. Needs Blender 5.2.

<img src="images/blender/magic-fit-sizes.png" alt="The Instant Edit panel with Magic Fit sizes on: a new Sizes group, the Export 12 Sizes button and the sizes it exports" width="362">

1. Pick sizes in Magic Fit's **Auto Resize** panel.
2. Tick **Export Magic Fit Sizes** in the Quick Export options (the gear next to Quick Export).
3. In the menu above **Quick Export**, pick **New Group...** or a group's **Add Sizes as Options**.
4. Press **Export N Sizes**, then **Export**. Each size is saved as its own option.

## Good to know

- Blender stays responsive while exporting. Press **Esc** to cancel.
- One of the game's own models needs a mod first: export it once without sizes.
- YAB sizes are listed one body at a time (Rue, YAB, Lava, LaRue), biggest first, Buff sizes last, with a `----------`
  option between bodies. Exporting into the group again sorts it the same way, so re-pick your size in Penumbra.
- **Simple Export / Import** has **Magic Fit Sizes** too, and saves a file per size.
