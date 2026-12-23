Send an animation to Blender as an action on your armature, for example to check clothing for clipping in motion.

| Way | You get | Where |
|---|---|---|
| **Pencil** on an animation | The animation file itself. Physics bones stay at rest. | Timeline window, **Animations** tab |
| **Record live pose** | Exactly what the game shows, physics included | Timeline window, **Blender** tab, **Record** |
| **Send this animation to Blender** on a `.pap` | Any mod's animation, without playing it | A [mod window](Mod-Windows) |
| **Send my character to Blender** | Your whole character, posed | [Quick Actions](Sending-Your-Character-to-Blender) |
| **Send motion to Blender** | The motion to edit and bring back with **Get motion from Blender** | [Timeline window](Editing-the-Timeline), **Blender** tab |

<!-- SCREENSHOT: images/blender/animation-action.png | Blender with a walk recording playing on the armature and the Pose panel -->

## Good to know

- The armature that receives it is set under the plugin's **sliders > Animation export**. Without a match, Blender
  uses the selected armature. **Key bone scale**, in the same place, also keys bone scale.
- The armature that comes with a model sent from the game works best.
- Recordings run at 60 fps. Set Blender's scene to 60 fps to keep every frame.
- Switch actions, or go back to the rest pose, in the add-on's **Pose** panel.
