**Check** in a [mod window](Mod-Windows) finds out why items don't show up, such as missing files, variants or
races, and offers fixes. Its **Clean up** tab shrinks textures, moves what every option shares into the default files,
tidies file locations and removes duplicate files.

<!-- SCREENSHOT: images/plugin/mod-check.png | The Check view: problems grouped by category with fixes ticked, and the inspector -->

1. Press **Check mod**. With **Use my collection** ticked, it also checks whether the mod is on and which other mods change it.
2. Read the **Problems** tab. Select a problem to see where it is and what to do. The sitemap button shows it in the mod.
3. Tick the fixes you want, or press **Tick all**. Shift-click ticks a range. **Recommended** goes back to the check's own ticks.
4. Press **Apply N fixes**. Affected files are backed up first, then the mod is checked again.

## What it checks

| Category | What it finds |
|---|---|
| **Models, materials and textures** | Missing files, bad texture paths and shaders that don't exist |
| **Item variants** | Material sets that are missing, hide the whole model or have placeholder textures |
| **Races** | Whether your character uses the mod's model, race models the game never loads, and races that keep their own model |
| **Other mods** | Whether the mod is on or installed twice, other mods that replace its files or use the same hair skeleton, and body mods it needs |
| **Mod files and meta.json** | Broken redirections, option groups and manipulations, and option files that can't be read |
| **Leftovers** | Unused files, and redirections for items the mod doesn't change |

The **Items** tab lists each model's variants and the materials they use. The **Races** tab shows which model each race
wears with this mod.

## Clean up

| Section | What it does |
|---|---|
| **Textures** | **Find textures** lists them with a size cap and format each, or one for all ticked. **Change N textures** converts them, checks the results and keeps only those that pass. |
| **Shared entries** | **Find shared entries** lists what every option of a group shares. **Move to default** moves it into the default files, then keeps one copy of each file where Penumbra keeps it |
| **File locations** | **Preview moves** lists them, then **Move files** puts the mod's files where Penumbra keeps them |
| **Duplicate files** | **Find duplicates** and tick the files to merge. **Remove duplicates** points every redirection at one copy and deletes the others |

## Good to know

- Fixes only change `meta.json` and delete unused files. Models and materials are never rewritten.
- Tick **Also delete files left unused by fixes** to remove those files too. They are backed up first.
- A guess for a missing file shows how sure it is: high, medium or low confidence.
- **Hide notes** leaves only errors and warnings. **Copy report** copies the whole list as text.
- No fix runs while an option file can't be read, because the mod's files would look unused.
- Every fix and clean-up is backed up ([how long](Backups-and-Undo)), and **Undo** in the plugin window's **History** tab
  puts it back.
- Fixes and clean-ups need Penumbra running.
- In **Textures**, only large uncompressed colour textures start ticked.
- A file another program has open stays where it is. Later, **Find shared entries** again and click **Move files**.
- Files that couldn't be deleted yet are counted at the top of **Clean up**. **Try again** removes them.
- If the game closes during a fix or clean-up, it shows in **History** as "stopped part-way" at the next start. **Undo** puts it back.
