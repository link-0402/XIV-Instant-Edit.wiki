Hair moves with the bones of its hair skeleton. Hair weighted with
[Magic Fit's](https://github.com/link-0402/MagicFit/wiki/Hair-Weights) **Hair Weights** uses one of the game's hair
skeletons, or one of its own.

| **Skeleton** in Magic Fit | What Quick Export does |
|---|---|
| **Best Match** or **Pick** | Sets the hair's EST entry in Penumbra, so the game loads that hair skeleton |
| **Own Skeleton** | Writes a new skeleton and its physics into the mod: [Custom hair skeletons](Custom-Hair-Skeletons) |

<!-- SCREENSHOT: images/plugin/hair-physics.png | Quick Export showing "Sets hair EST entry" after exporting hair weighted with Hair Weights -->

## Use a game hair skeleton

1. Weight the hair in Blender with **Hair Weights**, with **Skeleton** on **Best Match** or **Pick**.
2. The Instant Edit panel shows **Sets hair EST entry** with the skeleton's number.
3. Press **Quick Export**. The entry is set in every option that uses the model.

## Change how hair swings

Open the [Physics window](Body-Physics) and pick **Hair**. It saves into the mod your hair comes from.

## Good to know

- The EST entry is per race. If the hair was weighted for one race and you export it on another, no entry is set.
- Exporting the hair without Hair Weights removes only the entry Quick Export set, never ones you set yourself. Restoring
  a backup restores the entry too.
