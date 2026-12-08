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
3. Type `/ie`. The setup window picks a cache folder and installs the Blender add-on, Magic Fit (optional, needs
   Blender 5.2 or newer), the TGA save scripts and the Painter plugin for you. Close Blender while an add-on installs.
   You can set up anything you skip later in [Settings](Settings).

<img src="images/plugin/setup-blender.png" alt="The setup window's Blender step with two Blenders found, one with Install add-on" width="620">

## Check it works

1. Start Blender, press **N** and open the **IE - Instant Edit** tab.
2. The plugin's toolbar should show **Penumbra: OK** and **Blender: Online**.

- **Mismatch** means the plugin and add-on versions differ. Press **Update add-on** in **Settings > Editors**.
- An add-on installed from a file doesn't update by itself. **Switch add-on to GitHub** replaces it with the one that does.
- In Painter, enable the plugin once under **Python > xiv_instant_edit**.
- Give the TGA save scripts a hotkey in your image editor.

## Installing the add-on by hand

In Blender, open **Edit > Preferences > Get Extensions > Repositories > + > Add Remote Repository**, enter this URL, tick
**Check for Updates on Startup**, and install **XIV Instant Edit**. The setup window's **Copy repository URL** copies the URL for you.

```
https://raw.githubusercontent.com/link-0402/XIV-Instant-Edit/main/Blender-Addon/blender_repo/index.json
```

Setup can't find Microsoft Store programs or native Linux programs. Install those by hand; the save scripts are in
the [Tools folder](https://github.com/link-0402/XIV-Instant-Edit/tree/main/Tools).
