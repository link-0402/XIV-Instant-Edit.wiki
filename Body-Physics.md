The **Physics** window (Beta) builds physics for your chest and the areas your skeleton mod adds bones for, and edits the other physics files your character loads, such as hair. Open it with the main window's **Physics** button.

<img src="images/plugin/body-physics.png" alt="The Physics window on the Body file, with the Chest area selected and its Motion sliders" width="750">

1. Pick a file from the top strip: **Body**, **Face**, **Hair**, **Headgear** or **Top**. Hovering a tab names the mod it comes from. The body file opens first.
2. In **Simple**, pick a part such as **Chest** or **Butt** and move its sliders. The ball beside them shows how it
   will move, with an outline of how you opened it.

   | Slider | Sets |
   | --- | --- |
   | **Sag** | How far it hangs while you stand still |
   | **Bounce** | How much it swings while you walk and run |
   | **Wobble** | How long it swings on after you stop |
   | **Range** | How far it can swing at all |

   For every setting, switch to **Advanced**: pick an **Area**, **Chain**, **Point** or **Collision shape** in the left outline. Use **+ Add** to add areas your skeleton has bones for, or **+ New** to create a collision shape. The pinned header at the top of the right pane shows what is selected, what edits affect, and the **Mirror L/R** toggle, followed by focused tabs (**Motion**, **Collisions**, **Points**, **Area settings**).
3. Press **Fit to my body**. It measures your body, with your gear off, and lists the collision sizes and breast tips it
   would change; untick any you don't want, then apply.
4. Press **Preview** to see it on your character, or tick **Auto** to preview after every change. Your mods aren't
   changed, and **Stop preview** puts your saved physics back.
5. Press **Save** and type a **Mod name**. Each name is its own mod, so you can keep several and switch in Penumbra.
   Saving turns off your other saved physics mods for that file. Or pick **Into** to save into the mod the file came
   from; **Undo** puts its old file back. On **Hair**, **Save** always saves into the mod your hair comes from.

## Good to know

- Fix any red problems before you preview or save.
- **Simple** is for chest, pecs, butt, belly and thighs. Hair and other files open in **Advanced**.
- A slider can't go into its red stretch. Hover it to see why.
- More **Bounce** also moves **Wobble** and **Range**, which would hold it back.
- **Fit to my body** puts each breast tip in the middle of the breast, and fits left and right the same where your body is shaped the same.
- On a hair file, **Fit to my body** fits the chest and butt shapes your hair bumps into, without a list.
- Saving into the mod changes every option that uses the file. Exporting the hair again resets its springs and shapes.
- A save into a mod is listed in the History tab, where **Undo** puts its old file back later too.
- Hair saves only into the mod your hair comes from. A hair mod without its own physics file gets one in every option with that hair.
- In GPose, the walk and run buttons make your character move in place so you can watch it.
- The **Overlay** button shows your current selection on your character: the active area or chain, a ring on the selected point (and its mirror when **Mirror L/R** is on), or the selected collision shape lit green.
- Click any point, link or collision shape on your character to select it in the outline and inspector. With **Other areas** ticked under **Overlay**, click another area to switch to it.
- Drag the spring's dot on your character to move where it pulls.
- To use your other physics mods again, turn the ones you saved off in Penumbra.
- **+ Add** also offers IVCS groin bones, earring bones and hair skeletons made with Instant Edit, starting from
  values common physics presets use.
