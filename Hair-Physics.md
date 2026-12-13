Hair weighted with [Magic Fit's](https://github.com/link-0402/MagicFit) **Hair Weights** uses one of the game's hair
skeletons, or with **Own Skeleton** its own ([Custom hair skeletons](Custom-Hair-Skeletons)).
Quick Export sets the hair's EST entry in Penumbra automatically, in every option that uses the model.

<!-- SCREENSHOT: images/plugin/hair-physics.png | Quick Export showing "Sets hair EST entry" after exporting hair weighted with Hair Weights -->

## How it works

1. Weight the hair in Blender with Magic Fit's **Hair Weights** (**Skeleton** on **Best Match** or **Pick**).
2. The meshes get `xiv_est_hair` and `xiv_est_race` tags. The Instant Edit panel shows **Sets hair EST entry**
   with the skeleton ID.
3. Press **Quick Export**. The plugin sets the EST entry in Penumbra so the game loads the hair skeleton.

With **Own Skeleton** the panel shows **Builds a custom hair skeleton** and **Builds custom physics** instead, and
Quick Export writes the skeleton and its physics into the mod.

Exporting the hair without Hair Weights tags removes only the entry Quick Export set. Restoring a backup restores the
entry too.

## Physics

Tune a hair's own skeleton on the **Hair** file of the [Body Physics](Body-Physics) builder. **+ Add** adds an area for
chains that don't have one yet, starting from values common physics presets use.

## Good to know

- The EST entry is per race. If the hair is tagged for one race and you export it on another, no entry is set.
- Hair Weights removes the tags when it re-weights, so the skeleton always matches the latest weighting.
- A hair with its own skeleton shows **Builds a custom hair skeleton** and **Builds custom physics** under Quick
  Export. Untick physics to edit the mesh and keep physics you tuned by hand. Untick the skeleton to keep both;
  the export stops if the mesh uses a bone the skeleton doesn't have.
- Side locks and ponytail strands next to each other are tied together. In the builder the ties show in purple; click a
  strand's point to change, add or remove its ties.
