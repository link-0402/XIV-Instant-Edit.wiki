<img src="images/icon.png" alt="XIV Instant Edit" width="96" align="right">

# XIV Instant Edit

XIV Instant Edit is a Dalamud plugin for Final Fantasy XIV. It sends the models, textures and animations you
see in game straight into your editing software, and puts your changes straight back into your Penumbra mods.
No manual importing, exporting, TexTools round trips or file juggling: edit, save, and look at the result in game.

These pages explain the main features step by step. They describe **version 2.0.0** of the plugin and the
Blender add-on.

<!-- SCREENSHOT: images/plugin/main-window.png | The plugin window in game, On Screen tab with a character's gear listed -->

## New here? Start with these

1. [Installation and first-time setup](Installation-and-Setup): install the plugin and let it set up Blender and
   your image editor for you.
2. [A tour of the plugin window](The-Plugin-Window): what the tabs, buttons and status dots mean.
3. [Your first model edit](Editing-a-Model-in-Blender): send a piece of gear to Blender, change it, and see it in
   game a second later.

## What can I do with it?

| I want to... | Read this |
|---|---|
| Change the shape of gear, hair or a body in Blender | [Editing a model in Blender](Editing-a-Model-in-Blender) |
| Save my edit as a new mod option, a new mod or a mashup of several mods | [Choosing where your export goes](Export-Targets-Options-Mods-and-Mashups) |
| Learn the Blender side panel (mesh groups, attributes, tools) | [The Blender add-on](The-Blender-Add-on) |
| Recolour or retouch a texture in Photoshop, GIMP, Krita or Paint.NET | [Editing textures](Editing-Textures) |
| Paint directly on the model | [Painting in Substance Painter](Painting-in-Substance-Painter) |
| Bake my LivePose adjustments into an animation, fix an animation's skeleton or give bones back to physics | [Editing animations](Editing-Animations) |
| Check my outfit for clipping while walking, or bring any animation into Blender | [Animations in Blender](Animations-in-Blender) |
| Edit or export the game's own models (every hairstyle, face, gear piece) | [Game Files: browse and export](Game-Files) |
| Get rid of a visible seam between face and body | [Fixing the neck seam](Fixing-the-Neck-Seam) |
| Preview gear shaped for my race in Blender | [Racial scaling](Racial-Scaling) |
| Undo a change or get an old version back | [Backups and undo](Backups-and-Undo) |
| Change the cache folder, ports or notifications | [Settings](Settings) |
| Fix something that isn't working | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |

## The idea in one picture

```
   Game (what you see)                Your editor                    Penumbra mod
 ┌─────────────────────┐   send   ┌───────────────────┐  save / ┌────────────────────┐
 │ XIV Instant Edit    │ ───────► │ Blender, Photoshop│ export  │ your mod, updated  │
 │ plugin window (/ie) │          │ GIMP, Krita,      │ ──────► │ (with a backup),   │
 │                     │ ◄─────── │ Substance Painter │         │ character redrawn  │
 └─────────────────────┘  redraw  └───────────────────┘         └────────────────────┘
```

The plugin always knows which mod and which file a model or texture came from, so it can write your edit to
exactly the right place. Texture, animation and neck seam edits keep a backup of the file they replace, and
model exports can too (see [Backups and undo](Backups-and-Undo)).

## Links

- [Download and source code](https://github.com/link-0402/XIV-Instant-Edit)
- [Report a bug or suggest a feature](https://github.com/link-0402/XIV-Instant-Edit/issues)
- Made by Luci_xiv: [XIV Mod Archive](https://www.xivmodarchive.com/user/124593) ·
  [Bluesky](https://bsky.app/profile/xiv-luci.bsky.social) · [Ko-fi](https://ko-fi.com/luci_xiv)
