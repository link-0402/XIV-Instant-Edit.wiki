The [Timeline](Editing-the-Timeline) plays faces from the **Expressions** lane and mouth movements from the **Lip sync**
lane. Lips can also follow a sound.

<img src="images/plugin/timeline-faces.png" alt="An expression on the Expressions lane and lips that follow a sound on the Lip sync lane, with the lips' Mouth open in the side panel" width="900">

## Faces

1. Right-click the **Expressions** lane and pick **Add expression here**.
2. Pick a face. **From** in the face picker shows one mod's faces, or the game's.
3. Drag it into place and resize it like any event.

- Faces from different expression sets can share a timeline. Saving copies them, for your race and face, into the mod
  or your expression library. **Expressions to** in the Save window picks which.
- Tick **Keep** to hold a face after the timeline ends.
- A moving face has a **Speed** setting in the side panel, such as 50 for half speed.
- **Edit face** in a face's panel opens the face itself, to change it with layers. **Back** returns to the body.
- Open a face while your previewed body animation plays, and the body keeps playing with your edits under it.
- A face that holds one shape gets **Moves** in its length, to animate it over a set length.

## Build a face

On a face, **Add layer** offers layers made for faces:

| Layer | What it does |
|---|---|
| **Neutral face** | Starts from a resting face, and adds a Pose layer to key it |
| **Expression mix** | Adds the game's expressions together, with a slider for each. **Face parts** and **Side** pick what it changes. It adds onto the face under it, so start with **Neutral face** for a clean face. |
| **Mouth shapes** | Double-click the bar to add a shape (A, E, Ee, O, Oo, M for closed lips, or Rest); each blends into the next over **Blend** frames. **Amount** sets how far one shape goes. Tick **Moves** on a still face. |

Pose, Offset, Swing, Noise and the other motion layers work on faces too ([Bone layers](Bone-Layers)).

## Lips that follow a sound

**Add lip sync** on a sound makes lips that follow it: the mouth opens with the sound and rounds or widens with its
tone. They move with the sound and are made again on every save or preview. Some faces, like Angry or a big laugh,
hold the mouth still, as with the game's own lips.

- **Mouth open** sets how wide the lips open, up to 200%.
- Tick **Weight** under **Mouth open** to draw how wide the lips open over the sound, as with a layer's weight.
- **Go to sound** jumps to the sound the lips follow.
- **Add lip sync here** on the **Lip sync** lane adds one of the game's mouth motions instead.

## Good to know

- Where faces and lip sync are saved: [Saving animations](Saving-Animations#sounds-effects-and-faces).
- A face can be saved on its own into an expression library: pick **Library** under **Save to**.
  **All races** saves it into the library for every race and face.
  **Use on this event** then plays it on the face you opened it from, and **Use for** makes an emote such as /smile
  play it on every race and face, from a new mod.
- On a looping animation, a face from the first frame to the end shows on the first loop only when a later face takes over.
  **Start on frame 1** in its panel plays it on every loop.
- Expression libraries are the mods ticked under **Expressions** in [Settings](Settings) > **Cache** > **Libraries**.
- On expressions such as /smile, the face bones are listed on the **Kept** page of the [Bones window](The-Bones-Window).
