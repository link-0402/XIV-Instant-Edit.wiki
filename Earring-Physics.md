Earring physics lets earrings swing on custom faces. The earring bones mod adds five face bones per side (ten total), chained
from the earlobe down. Needs [Magic Fit](https://github.com/link-0402/MagicFit).

<img src="images/plugin/earring-physics.png" alt="The Physics window with the Earrings area selected and its Motion sliders" width="750">

## Setup

1. Install the **Earring Bones** mod for your race and face from the mod's page. It replaces your face skeleton.
2. Open the [Body Physics](Body-Physics) builder. Under **+ Add**, pick the earring bones.
3. Tune the sliders, then press **Preview** to see them swing.
4. Press **Save** to save it as a physics mod.

On Viera the earring physics is in the face phyb, so it works on its own. On Miqo'te and Au Ra the earring
simulator ships as a separate file you import into your body physics with **+ Import from a file**.

## Modeling an earring

Weight one part per bone: the ring or hook to `j_ex_earring_a`, then a ~1.5 cm part to `b`, and so on down to
`e`. Left and right sides have their own chains (`_l` and `_r`).

## Good to know

- Available for Miqo'te F, Viera F (faces 1–4) and Au Ra F (faces 1–4).
- If you rebuild your body physics without the imported earring area, the earring physics turns off. Re-import
  the file or add the area again.
- On Viera the face phyb replaces the whole file, so it conflicts with rabbit-ear physics mods.
- Long earrings can swing through the neck. Add collision shapes in the [Body Physics](Body-Physics) editor if
  needed.
