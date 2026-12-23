The **Physics** window (Beta) builds physics for your chest and the areas your skeleton mod adds bones for, and edits the
other physics files your character loads, such as hair. Open it with the main window's **Physics** button.

<img src="images/plugin/body-physics.png" alt="The Physics window on the Body file, with the Chest area selected and its Motion sliders" width="750">

1. Pick a file from the top strip: **Body**, **Face**, **Hair**, **Headgear** or **Top**. Hovering a tab names the mod it
   comes from. The body file opens first.
2. Change how it moves in [Simple](#simple) or [Advanced](#advanced).
3. On **Body** or **Hair**, take your gear off and press **Fit to my body**: [Fit to my body](#fit-to-my-body).
4. Press **Preview** to see it on your character, or tick **Auto** to preview after every change. Your mods aren't
   changed, and **Stop preview** puts your saved physics back.
5. Press **Save**: [Save](#save).

## Simple

Pick a part such as **Chest** or **Butt** and move its sliders. The ball beside them shows how it will move, with an
outline of how you opened it.

| Slider | Sets |
| --- | --- |
| **Sag** | How far it hangs while you stand still |
| **Bounce** | How much it swings while you walk and run |
| **Wobble** | How long it swings on after you stop |
| **Range** | How far it can swing at all |

- **Simple** is for chest, pecs, butt, belly and thighs. Hair and other files open in **Advanced**.
- A slider can't go into its red stretch. Hover it to see why.
- More **Bounce** also moves **Wobble** and **Range**, which would hold it back.
- **Reset** puts the part back to how you opened it.

## Advanced

**Advanced** has every setting. Pick an area, chain, point or collision shape in the outline on the left, and change it on
the right. An area has the **Motion**, **Collisions**, **Points** and **Area settings** tabs. The header above them shows what
your edits affect and the **Mirror L/R** toggle.

- **+ Add** adds areas your skeleton has bones for, starting from values common physics presets use. It also offers IVCS
  groin bones, earring bones and hair skeletons made with Instant Edit.
- **+ Add** > **Import from a .phyb file** copies areas from another physics file.
- **+ New** creates a collision shape.

## Fit to my body

It measures your body and lists the changes it suggests, such as collision sizes and breast tips. Untick any you
don't want, then apply them.

- Take your gear off first. The fit measures what you wear.
- It puts each breast tip in the middle of the breast, and fits left and right the same where your body is shaped the same.
- On a hair file it fits the chest and butt shapes your hair bumps into, without a list.
- On Lalafell and children it leaves the chest, butt and groin alone.
- **Show results** opens the list again.

## Save

Type a **Mod name** to save as a mod of its own. Each name is its own mod, so you can keep several and switch in Penumbra.
Saving turns off your other saved physics mods for that file.

Or pick **Into** to save into the mod the file came from. This changes every option that uses the file. **Undo save** puts
the old file back, and so does **Undo** in the **History** tab later.

**Hair** always saves into the mod your hair comes from. A hair mod without its own physics file gets one in every option
with that hair.

## On your character

- **Overlay** shows what you selected on your character: the area or chain, a ring on the selected point, or the
  collision shape in green.
- Click any point, link or collision shape on your character to select it. With **Other areas** ticked under **Overlay**,
  click another area to switch to it.
- Drag the spring's dot on your character to move where it pulls.
- In GPose, the walk and run buttons make your character move in place so you can watch it.

## Good to know

- Fix any red problems before you preview or save.
- **Ctrl+Z** and **Ctrl+Y** undo and redo.
- Exporting a hair with its own skeleton again keeps your motion settings, but rebuilds its springs, ties and body shapes. Untick
  **Builds custom physics** to keep the physics as it is: [Custom hair skeletons](Custom-Hair-Skeletons#3-export).
- To use your other physics mods again, turn the ones you saved off in Penumbra.
