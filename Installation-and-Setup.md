## You need

- XIVLauncher with Dalamud, and Penumbra 1.7.1.0 or newer.
- Optional: Blender 4.5 or newer (5.2 for Magic Fit features), an image editor that saves 32-bit TGA (Photoshop,
  GIMP, Krita, Paint.NET), Substance 3D Painter 10.0.1 or newer, SimpleHeels, Glamourer.

## Install

1. Type `/xlsettings`, open **Experimental**, and add this under **Custom Plugin Repositories**. Tick **Enabled**
   and press **Save and Close**.

   ```
   https://raw.githubusercontent.com/link-0402/DalamudPlugins/main/repo.json
   ```

2. Type `/xlplugins` and install **XIV Instant Edit**.
3. Type `/ie`. The setup window opens the first time.

## Set up

Only the cache folder is required. You can set up anything you skip later in [Settings](Settings).

| Step | What to do |
|---|---|
| **Cache** | Pick a folder for backups and working files, on a drive with a few GB free |
| **Blender** | Close Blender and press **Install add-on** next to the version you use |
| **Magic Fit** | Optional, for weights and resizing. Needs Blender 5.2 or newer |
| **Textures** | Pick your image editor and press **Install save scripts**, then give the scripts a hotkey in the editor |
| **Painter** | Tick **Paint textures in Substance Painter**, press **Install Painter plugin**, then enable it once in Painter under **Python > xiv_instant_edit** |

<img src="images/plugin/setup-blender.png" alt="The setup window's Blender step with two Blenders found, one with Install add-on" width="620">

## Check that everything connects properly

1. Start Blender, press **N** and open the **IE - Instant Edit** tab.
2. The plugin window should show **Penumbra: OK** and **Blender: Online**.

If it shows something else, see [Troubleshooting](Troubleshooting-and-FAQ).

## Installing the add-on by hand

In Blender, open **Edit > Preferences > Get Extensions > Repositories > + > Add Remote Repository**, enter this URL, tick
**Check for Updates on Startup**, and install **XIV Instant Edit**. The setup window's **Copy repository URL** copies the URL for you.

```
https://raw.githubusercontent.com/link-0402/XIV-Instant-Edit/main/Blender-Addon/blender_repo/index.json
```

## Good to know

- An add-on installed from a file doesn't update by itself. **Switch add-on to GitHub** replaces it with the one that does.
- A Blender that isn't listed, for example one unpacked from a ZIP, can be added with **Add Blender manually**.
- Setup can't find Microsoft Store programs or native Linux programs. Install those by hand; the save scripts are in
  the [Tools folder](https://github.com/link-0402/XIV-Instant-Edit/tree/main/Tools).
