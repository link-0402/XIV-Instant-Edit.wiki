**Optimise textures** makes the mod textures your character wears smaller, without changing how they look. Sync
plugins then count less texture memory for you. It's a card in [Quick Actions](Quick-Actions).

<img src="images/plugin/optimise-textures.png" alt="The Optimise textures card with automatic optimising on and its totals" width="700">

1. Press **Optimise now** to optimise every texture of your current look.
2. Or tick **Optimise textures automatically** to optimise new textures a few seconds after they load.
3. **Restore originals** puts your character's original textures back.

## What it does

- Compresses uncompressed textures, then checks the result. If anything the game reads would change, the texture is
  kept as it was.
- Shrinks textures of a single colour to 16 × 16.
- With **Also refit hair and gear that use only part of their textures**, crops textures that use a small area, such as
  many Sims 4 hair ports, and fixes the model's UVs to match.

## Good to know

- Only your own modded textures are changed. Optimised files change for every mod option and outfit that uses them.
- It waits until combat, cutscenes, GPose and loading screens are over.
- The originals are backed up first, and each run is listed in the **History** tab ([Backups and undo](Backups-and-Undo)).
- The originals can be restored for as long as backups are kept ([how long](Backups-and-Undo#good-to-know)). Restored
  textures are skipped until you press **Optimise now** again.
- Textures with an open session are skipped.
- A notification says what each run compressed, resized or cropped. The card shows the totals so far.
