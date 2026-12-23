The **File Stash** opens Sims 4 `.package` files, Unity `.unitypackage` files and folders of loose files, so you can
drag their models and textures into a mod. Open it with **File Stash** at the top right of the
[build window](Building-a-New-Mod) or a [mod window](Mod-Windows).

<img src="images/plugin/file-stash.png" alt="The File Stash on its Textures tab, an opened folder selected and its textures grouped by item" width="750">

```mermaid
flowchart LR
    P[".package or .unitypackage"] -->|Scan and Extract| S[File Stash]
    F[Folder of files] -->|Open a folder| S
    S -->|Drag textures onto nodes| B[Build window or mod window]
    S -->|Send to Blender| BL[Blender]
    BL -->|Save to Stash| S
    B -->|Build mod| M[Penumbra mod]
```

## Import a package

1. Drop a `.package` or `.unitypackage` on the window, or pick it under **Package**, and press **Scan**. If the window shows
   your stash, press **Import a package** at the top first.
2. Tick the files to extract. On a Sims package, check each texture's **Role** against its preview. On a Unity package,
   **Tick** picks textures, models or both.
3. Keep the **Output** folder, which is in the cache folder, or pick another.
4. Press **Extract**. The stash opens with the files.

<img src="images/plugin/package-import.png" alt="A Sims package scanned in the File Stash, its meshes listed to tick before Extract" width="750">

**Add packages** scans more packages of the same kind into one folder. Sims and Unity packages can't be mixed.

## Use the stash

- **Open a folder** (or the folder button above the list) adds a folder of loose files, such as a VRChat avatar's. Nothing is
  written to it. Dropping a folder on the list does the same.
- The tabs sort files into **Models**, **Textures**, **Materials**, **Animations** and **Other**. Textures are grouped by
  the item they belong to.
- Drag a row onto a texture or model node in the build window or a mod window. Ctrl+click or Shift+click marks several
  files of the same kind; drag one to drag them all.
- Select a material in the build window's **Set-up** first, then press **Apply to** on the **Materials** tab to fill its
  diffuse, normal and mask in one go. Right after you extract a Sims package, **Apply all to** at the top fills in its
  diffuses (as variants), normal and specular.
- The link button beside a folder merges it with another, such as textures kept apart from their model. The two read as
  one, and no file is moved.

## Models

Model nodes take `.mdl` files only. Sims models come out as `.glb`, and Unity models keep their own format:

1. On the **Models** tab, mark the models and press **Send to Blender**.
2. Fit and weight them in Blender.
3. Press **Save to Stash** in the add-on's **Simple Export / Import** panel. The `.mdl` goes back into the folder the
   model came from.
4. Drag the `.mdl` onto the item's race model node in the build window.

## Good to know

- Sims hair gets an alpha map cut from its texture. Hat versions and all but one light diffuse start unticked.
- **Stop** cancels a scan or an extraction. Nothing is saved, and an earlier extraction stays as it was.
- The red trash deletes an extraction folder and its files. The **X** on an opened folder only takes it off the list.
- Only the first 5000 files of a folder are listed.
- How textures from other games are fitted to the game's materials: [Materials and textures in a new mod](Materials-and-Textures-in-a-New-Mod).
