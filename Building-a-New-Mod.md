The **build window** (Beta) makes a new mod from another game's gear, weapons or animations. Open it from the
[Mod Browser](The-Mod-Browser) with **Build a new mod**.

<!-- SCREENSHOT: images/plugin/build-window.png | The build window with an item's set-up tree and the material inspector -->

1. **Add from game**: pick the FFXIV gear, weapon, minion, mount, feature or animation to replace.
2. **Set-up**: drop your models and textures on its tiles.
3. Optional: make groups of options and choose what goes into each (**Goes into**).
4. **Build**: writes the mod into Penumbra.

Building again updates the same mod. **Edit built mod** opens it in a mod window, which has the same panes.
**Start over** empties the build window.

## Good to know

- A minion or mount changes every colour of its model; the **shared model** badge names them. Chocobo and magitek
  mounts are one item per part.
- **File Stash** (top right) opens a Sims 4 `.package`, a Unity `.unitypackage` or a folder of loose files. Drag
  models and textures from its list onto your tiles.
- Drop a model from the stash onto an item with no materials, and it gets one material per material in the model. Use
  **+ Material > Fit to model** to do this again.
- A material with only a diffuse texture can become dyeable; Fit to model asks first. Pressing **Dyeable** on the
  Diffuse texture does it by hand, and **Edit parts** shows its colour parts.
- Drag an option onto another option, the default files or a group's option of the same name to move it there. Drag
  a group onto another group to merge them: options of the same name become one.
- Right-click a group or option to rename it, **Copy** it or **Cut** an option, then paste. A copy is pasted empty
  with the same names. A cut option moves with what is in it.
- If your textures are in another folder than the model, click the link button beside a stash folder and pick the other
  folder. The two read as one, and no file is moved.
- New textures pick their compression on their own. They stay uncompressed if compressing would change how they look.
- On a material you made, **Load** fills in a preset's shader and texture slots. You can type in each texture slot's path.
- The **Metal** preset gives a material gold colour rows and placeholder textures, so it shines with no textures of your own.
- Textures from other games are made to fit: a normal's blue becomes its opacity, and a mask is made from the roughness, metallic and occlusion maps.
