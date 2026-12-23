Earring physics lets earrings swing on custom faces. The earring bones mod adds five face bones per side (ten total), chained
from the earlobe down.

<img src="images/plugin/earring-physics.png" alt="The Physics window with the Earrings area selected and its Motion sliders" width="750">

## Setup

1. Install the **Earring Bones** mod for your race and face. It replaces your face skeleton.
2. Press **Physics** in the plugin window to open the [Physics window](Body-Physics).
   - On Miqo'te and Au Ra, pick **Body**, switch to **Advanced** and pick **Earrings (Custom)** under **+ Add**. Or import the
     file that comes with the mod with **+ Add** > **Import from a .phyb file**.
   - On Viera, the physics is already in the face file. Pick **Face** to change it.
3. Tune the sliders, then press **Preview** to see them swing.
4. Press **Save**.

## Modelling an earring

[Magic Fit's](https://github.com/link-0402/MagicFit/wiki/Earring-Weights) **Earring Weights** weights an earring for you.

By hand, weight one part per bone: the ring or hook to `j_ex_earring_a`, then a ~1.5 cm part to `b`, and so on down to
`e`. Left and right sides have their own chains (`_l` and `_r`).

## Good to know

- Available for Miqo'te F, Viera F (faces 1–4) and Au Ra F (faces 1–4).
- If you rebuild your body physics without the earring area, the earring physics turns off. Add the area again.
- On Viera the face physics replaces the whole file, so it conflicts with rabbit-ear physics mods.
- Long earrings can swing through the neck. Add collision shapes in the Physics window if needed.
