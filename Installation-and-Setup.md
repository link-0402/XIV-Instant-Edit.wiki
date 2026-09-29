# Installation and first-time setup

This page gets you from nothing to a working setup. It takes about ten minutes, most of which is Blender
installing the add-on.

## What you need

| Program | Needed for | Notes |
|---|---|---|
| [XIVLauncher](https://goatcorp.github.io/) with Dalamud | everything | |
| [Penumbra](https://github.com/xivdev/Penumbra) 1.7.1.0 or newer | everything | Instant Edit reads your mods through Penumbra and writes your edits back into them. |
| [Blender](https://www.blender.org/) 4.5 up to (not including) 5.3 | model editing, animations in Blender | 4.5 LTS and 5.2 LTS are tested. |
| An image editor that saves 32-bit TGA files | texture editing | Photoshop CC or newer, GIMP 2.10 / 3.x, Krita 5 / 6, Paint.NET, or anything else that saves TGA. |
| [Adobe Substance 3D Painter](https://www.adobe.com/products/substance3d/apps/painter.html) 10.0.1 or newer | painting on the model (optional) | Adobe or Steam version. |
| LivePose (Dalamud plugin) | baking pose adjustments into animations (optional) | |
| Glamourer (Dalamud plugin) | optional | Lets the On Screen list refresh by itself when your appearance changes. |

You only need the programs for the things you want to do. If you only edit textures, you don't need Blender.

## Step 1: Install the plugin

1. In the game, type `/xlsettings` and open the **Experimental** tab.
2. Under **Custom Plugin Repositories**, paste this address and press **+**:

   ```
   https://raw.githubusercontent.com/link-0402/DalamudPlugins/main/repo.json
   ```

3. Tick **Enabled** next to it, then press **Save and Close**.
4. Type `/xlplugins`, go to **All Plugins**, search for **XIV Instant Edit** and press **Install**.

<!-- SCREENSHOT: images/plugin/custom-repo.png | Dalamud settings, Experimental tab, with the Instant Edit repository added -->

## Step 2: Run the first-time setup

The first time you open the plugin (type `/ie`), a setup window walks you through everything. Press **Next** to go
forward and **Back** to go back. Every step except the cache folder can be skipped and done later from
[Settings](Settings).

<!-- SCREENSHOT: images/plugin/setup-welcome.png | First-time setup, Welcome page with the plugin checks (Penumbra, Glamourer, LivePose) -->

1. **Welcome.** A short overview, and a check of the plugins Instant Edit works with. Penumbra is required;
   Glamourer and LivePose are optional.
2. **Cache.** Choose a folder where Instant Edit keeps its working files: models on their way to Blender, the TGA
   files you're editing, and a library of skeletons for animations. Pick a drive with a few GB free.
   **Use the default** puts it in your local app data folder on the Windows drive. Instant Edit makes its own
   sub-folder inside the folder you choose.
3. **Blender.** Setup lists every Blender it finds on your PC. Press **Install add-on** next to the one you use.
   - Blender must be **closed** while it installs.
   - The add-on is installed from GitHub with **Check for Updates on Startup** turned on, so it updates itself
     together with the plugin.
   - A Blender that isn't listed (for example one unpacked from a ZIP) can be added with
     **Add a Blender that isn't listed**.
4. **Textures.** Pick the image editor you want textures to open in. For Photoshop, GIMP and Krita, press
   **Install save scripts**: they add a one-click "save as flattened TGA" command
   (see [Editing textures](Editing-Textures#saving-the-right-way)). Photoshop asks for administrator permission,
   because its scripts folder is in Program Files. Paint.NET needs nothing.
5. **Painter** (optional). Tick **Paint textures in Substance Painter** and press **Install Painter plugin**.
   Then start Painter once and enable the plugin under **Python > xiv_instant_edit**.
6. Press **Finish**.

<!-- SCREENSHOT: images/plugin/setup-blender.png | First-time setup, Blender step with a found Blender and the Install add-on button -->

## Step 3: Check that everything talks to each other

1. Start Blender. In the 3D Viewport, press **N** to open the sidebar and click the **IE - Instant Edit** tab.
   The link icon in the **Instant Edit** header shows that Blender is listening.
2. In game, type `/ie`. The toolbar of the plugin window shows status dots:
   - **Penumbra: OK** means Penumbra is running.
   - **Blender: Online** means Blender and the add-on are running and are the same version as the plugin.
     **Mismatch** means one of them is older: update it (see below).
   - **Painter** appears when Substance Painter painting is turned on.

<!-- SCREENSHOT: images/plugin/status-dots.png | The toolbar with Penumbra OK and Blender Online status dots -->

That's it. Continue with [a tour of the plugin window](The-Plugin-Window) or go straight to
[your first model edit](Editing-a-Model-in-Blender).

## Installing the Blender add-on by hand

Setup does this for you. If you prefer to do it yourself:

1. In Blender, open **Edit > Preferences > Get Extensions**.
2. Click **Repositories**, then **+**, then **Add Remote Repository**.
3. Enter this address:

   ```
   https://raw.githubusercontent.com/link-0402/XIV-Instant-Edit/main/Blender-Addon/blender_repo/index.json
   ```

4. Tick **Check for Updates on Startup** (strongly recommended).
5. Find **XIV Instant Edit** in the list and click **Install**.

## Keeping things up to date

The plugin and the Blender add-on must always be the **same version**. Other combinations are not supported
and can behave strangely.

- The plugin updates through Dalamud like any other plugin.
- The add-on updates when Blender starts, if **Check for Updates on Startup** is on. Blender's updater sometimes
  misses an update: if the plugin shows **Mismatch**, open **Settings > Editors** in the plugin and press
  **Update add-on**, or update it in Blender's **Get Extensions**.
- When Settings offers **Update save scripts** or **Update Painter plugin**, press it and restart that program.

## Programs setup can't find

Setup looks in the usual Windows places: the installed-apps list, Program Files, Steam libraries and running
programs. It does not find Microsoft Store versions, or native Linux programs next to a Wine install of the game.
Set those up by hand: the add-on as above, and the save scripts from the
[Tools folder](https://github.com/link-0402/XIV-Instant-Edit/tree/main/Tools).

Setup still lists versions it can't use, with the reason (for example a Blender that is too new, GIMP before 2.10,
Krita before 5, Painter before 10.0.1), but won't install into them.
