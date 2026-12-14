A custom hair skeleton gives a hairstyle its own bone chains, built from the hair's shape, for hair no game skeleton fits.
[Magic Fit](https://github.com/link-0402/MagicFit) builds the chains in Blender, Quick Export writes the skeleton and its
physics into the mod, and the Physics window tunes the swing in game.

Needs Blender 5.2 and Magic Fit (installed from the setup window or **Settings**).

<img src="images/blender/hair-skeleton-overview.png" alt="A ponytail hair in Blender with its own bone chains, the Magic Fit Hair sub-tab on Own Skeleton with the chain list" width="750">

## 1. Get the hair into Blender

1. Start Blender, press **N** and open the **IE - Instant Edit** tab.
2. In game, press the **pencil** on the hair:
   - [On Screen](On-Screen): the hair you wear, under **Character features**.
   - A [mod window](Mod-Windows): a hair from one of your mods.
   - [Game Files](Game-Files): **Hair**, then a hairstyle. Your first change goes into a new mod.
3. The hair arrives in an `Instant Edit [...]` collection on an armature with the game's skeleton.

<img src="images/blender/hair-skeleton-import.png" alt="A hair sent from the game to Blender, with the Instant Edit panel showing its meshes and materials" width="750">

### Your own hair mesh

To replace the hair with a mesh from somewhere else:

1. Send the hairstyle it replaces, as above.
2. Import your mesh and move it into the same `Instant Edit [...]` collection. Delete the old hair meshes and give the
   new ones their names (group and part, like `0.0 Hair`).
3. Give it the old hair's material.
4. Line it up on the head with Magic Fit's **Line Up** (Hair mode).

## 2. Build the chains with Magic Fit

1. Delete the armature that came with the hair. Otherwise the new chains won't show properly.
2. Open the **Magic Fit** tab, then **Weights** → **Hair**.
3. Pick the hair's **Race**.
4. Set **Skeleton** to **Own Skeleton**.
5. Set **Hair Type**: **Ponytail** for hair tied into one tail, else **Loose**.
6. Select the hair and click **Detect** to set the chain counts, or set them yourself.
7. Click **Hair Weights**. When the hair is split over several meshes, select them all and turn on the arrow next to it.

<img src="images/blender/hair-skeleton-magic-fit.png" alt="Magic Fit's Hair sub-tab with Skeleton on Own Skeleton, Hair Type Ponytail, the chain counts, Detect and the Hair Weights button" width="354">

Hair Weights makes a new **Hair Skeleton** armature with the chains (`j_ex_hair_01_a`, `j_ex_hair_01_b` and so on), and
the panel lists them with their kinds.

| Setting | Chains |
| --- | --- |
| **Back Chains** | Down the back, side by side, 0 to 4 (Loose) |
| **Ponytail Chains** | The tied tail, 0 to 3 (Ponytail) |
| **Left Side Chains**, **Right Side Chains** | The character's left and right side, 0 to 2 each |
| **Bang Chains** | Across the front, 0 to 6. On short hair they go all around the head. |
| **Bun Chains** | One per bun or topknot standing on the head, 0 to 2 |

All settings: [Hair Weights in the Magic Fit wiki](https://github.com/link-0402/MagicFit/wiki/Hair-Weights#own-skeleton).

### Fix the chains

The chains Hair Weights builds rarely fit right away. Check that each chain runs through its own strand:

1. Select the **Hair Skeleton** armature and press **Tab** for Edit Mode.
2. Move each chain's bones into its hair: the first bone where the strand leaves the head (for a ponytail, where it's
   tied), the joints down the middle of the strand to its tip.
3. Add a chain for a lock that has none (see **Add Chain** below).
4. Set **Neck Weight** to 0.
5. Back in Object Mode, select the hair meshes and click **Hair Weights** again.

<img src="images/blender/hair-skeleton-fix.png" alt="Left: the chains as built, the ponytail chains starting at the neck and the side chains bunched low. Right: fixed, the ponytail chains start where the tail is tied and each side lock has its own chain" width="750">

### Change the chains

<img src="images/blender/hair-skeleton-chains.png" alt="The chain list under Hair Weights: five chains with their bone counts and kinds, the eye, the minus button and Rebuild Chains" width="354">

- **Kind** in the chain list sets how the game swings that chain: **Bangs**, **Side**, **Back**, **Ponytail** or **Bun**.
- The eye shows only the chains.
- To add a chain: in the hair's Edit Mode, select the hair it should run along (one row of vertices is enough) and
  click **Add Chain**. **Bones** in the Adjust Last Operation panel sets how many bones it gets.
- To delete a chain: click it in the list and click **−**.
- Move, add or delete bones in the armature's Edit Mode.
- **Rebuild Chains** builds new chains from the counts. Your edits are lost.

Click **Hair Weights** again after any change: it keeps your chains and bones. Touch up with **Paint Hair Weights** in
the **Hair Brush** panel.

## 3. Export

1. Under **Quick Export**, the panel shows **Builds a custom hair skeleton** and **Builds custom physics**, both
   ticked.
2. Optional: tick **Hair Wind** (in the gear next to Quick Export, or under **Options** → **Export**) and set
   **Wind Strength**, so the hair ends sway.
3. Press **Quick Export**.

<img src="images/blender/hair-skeleton-export.png" alt="The Instant Edit panel: Quick Export with Builds a custom hair skeleton and Builds custom physics ticked, and Hair Wind with Wind Strength under Options, Export" width="372">

The skeleton and its physics go into the hair's mod, one for each race the mod uses the hair for. The hair's EST entry is
set in every option with that hair, and your character is redrawn.

When you export again:

| Ticked | What happens |
| --- | --- |
| Both | A new skeleton and physics. Chains over the same bones keep what you tuned in game; ties and body shapes are rebuilt. |
| **Builds a custom hair skeleton** only | A new skeleton. The mod's physics stays as it is. |
| Neither | The mod's skeleton and physics stay. The export stops if the mesh uses a bone the skeleton doesn't have. |

## 4. Tune it in game

This is done automatically at export time already, so this is section is merely relevant for manual changes, if you want to make any.

1. Open **Open physics editor** on its [Quick Actions](Quick-Actions) card.
2. Pick **Hair** in the top strip.
3. Pick a **Hair (Custom)** area, a strand (**Hair strand 1**, ...) or a point in the left outline. Each kind of chain,
   and each side's side hair, is its own area.
4. Change the sliders on **Motion**, **Collisions** and **Points**. Wind direction is under **Area settings**.
5. Press **Fit to my body**, with your gear off, to fit the chest and butt shapes the hair bumps into.
6. Press **Preview**, or tick **Auto**. In GPose, the walk and run buttons make your character move in place.
7. Press **Save**. It saves into the hair's mod, for every option with that hair. **Undo** puts the old file back.

<img src="images/plugin/hair-skeleton-physics.png" alt="The Physics window on the Hair file: three Hair (Custom) areas, the first selected with its Motion sliders" width="750">

Side locks and ponytail strands next to each other are tied together. Turn on **Overlay** and tick **Ties and links**
to see the ties in purple on your character. Click a strand's point to change, add or remove its ties.

<img src="images/plugin/hair-skeleton-ties.png" alt="The Physics overlay on a ponytail from behind: two chains with their points, purple ties between them and the shoulder collision shapes in green" width="400">

More on the window: [Body physics](Body-Physics).

## Good to know

- The **Race** you pick in Magic Fit must be one the mod uses the hair for.
- A hair skeleton has at most 64 bones. Magic Fit keeps its chains to 48.
- Custom hair skeletons export only with **Quick Export**, not with **Simple Export**, **Export Magic Fit Sizes** or
  **Save as c0801 Model**. **Create Mashup...** and **Save as New Mod...** always build both.
- Each skeleton gets a number no other mod uses. [Checking and cleaning up](Checking-and-Cleaning-Up-a-Mod) flags it
  when another mod uses the same one.
- To go back to a game skeleton, give the hair **Hair Weights** with **Best Match** and export again. The custom
  skeleton and its EST entry are removed.
- Restoring a backup in Blender's **Backups** panel or **Undo** in the History tab puts the old skeleton back too.

## If it doesn't work

- **"... none of their armatures have a hair rig"** → some of the hair isn't on the armature Hair Weights built. Select
  all hair meshes, turn on the arrow and click **Hair Weights** again.
- **"... is weighted to the hair skeleton's own bones"** → click **Hair Weights** again with **Own Skeleton**.
- **"The hair rig is built for c0801, but ... is used for ..."** → pick that race in Magic Fit and click **Hair Weights**
  again.
- **"... Tick Builds a custom hair skeleton."** → tick it and export again.
- **A chain swings wrongly** → check its **Kind** in Magic Fit's chain list.
- **Some hair doesn't move** → raise that area's count or click **Detect**, then **Rebuild Chains**.
