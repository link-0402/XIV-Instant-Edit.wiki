1. Press the **brush** on a texture in [On Screen](On-Screen) or a [mod window](Mod-Windows).
2. Edit the TGA that opens in your image editor.
3. Save it over the same file as a flattened 32-bit TGA. The game updates a moment later.

<img src="images/plugin/texture-row.png" alt="On Screen filtered to Textures, with a hover preview and the brush button on each row" width="750">

In **On Screen**, **Edit here** in a texture's menu opens the [Texture Editor](The-Texture-Editor) in game instead:
adjust its channels or paint on it, see your character update a second later, then **Save**.

Every save makes a backup first. If other models use the same texture file, they will be affected too.

```mermaid
flowchart LR
    B[Brush on a texture] --> T[TGA opens in your editor]
    T -->|Save over the TGA| S[Backup, then saved into the mod]
    S --> G[Character redraws]
    T -->|Save as a variant| V[New option in the mod]
```

## Save scripts

They save a flattened TGA and leave your layers alone. Setup installs them; give them a hotkey.

| Editor | Save | Save as a variant |
|---|---|---|
| Photoshop | **File > Scripts > SaveFlattenedTGA** | **SaveFlattenedTGAVariant** |
| GIMP | **File > Export > Save Flattened TGA (In Place)** | **Save Flattened TGA As Variant...** |
| Krita | **Tools > Scripts > Save Flattened TGA (In Place)** | **Save Flattened TGA As Variant...** |
| Paint.NET | **Save**, pick 32-bit | Save a copy under a new name |

A variant becomes an option in a `<texture> variants` group of the mod.

## Good to know

- Sizes must be a multiple of 4 on each side, up to 8192.
- A compressed texture you save stays compressed unless that would change how it looks.
- Unmodded textures (shown with **Include vanilla**) ask for a mod name on the first save.

## Sessions

Each opened texture is a session under **Open sessions** in the **History** tab. It watches the TGA until you stop it.

<img src="images/plugin/sessions.png" alt="Open sessions at the top of the History tab: two texture session cards with their buttons" width="750">

| Button | Does |
|---|---|
| Pencil | Open the TGA again |
| Folder | Open the session's working folder |
| Pause / Play | Stop or start reacting to saves |
| Circular arrow | Retry the last save |
| Link | **Reconnect** after a **Conflict**: take the mod's file as it is now |
| Clock | Restore the original or an earlier save, then pause |
| Trash | Discard the working files. The mod and backups stay. |

**Clean up all sessions** discards every session and Painter project at once. Mods and backups are kept.

A session with no saves for a day pauses. Press the pencil or play to resume.

Every save is also a row under **History**. Open it to restore any saved version, even after the session is discarded.
