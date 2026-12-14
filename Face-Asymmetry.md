**Make face asymmetric** gives each side of your face its own texture space, so you can paint the sides differently. It's
a card in [Quick Actions](Quick-Actions).

<img src="images/plugin/face-asymmetry.png" alt="The Make face asymmetric card with Skin and Brows and lashes ticked" width="700">

1. Tick what to split: **Skin**, and **Brows and lashes** to give them their own sides too.
2. Press **Make asymmetric**. A preview mod goes on in your collection.
3. Look at your face, then press **Apply to my mods** to keep it, or **Discard preview**.
4. Paint each side, for example with the **roller** in [Substance Painter](Painting-in-Substance-Painter).

```mermaid
flowchart LR
    A["Both sides of the face use the same texture"] -->|Make asymmetric| B["Twice as wide: the original on the right, a mirrored copy on the left"]
    B --> C[Paint each side on its own]
```

## Good to know

- The face textures become twice as wide: the right half is the original, the left half a mirrored copy you can paint over.
- Only the files your character uses change. They are backed up first, and **Undo** in the **History** tab puts them back.
- Faces from the game go into a new **IE - Face Asymmetry** mod.
- Tick **Automatically** to fit new face textures, such as makeup, to a face you already split with the button. It never changes the face model. It writes straight into your mods, with no preview. A discarded or undone face is skipped until you press the button again.
- A face that already has separate sides, or whose UVs aren't mirrored at the centre, can't be split.
