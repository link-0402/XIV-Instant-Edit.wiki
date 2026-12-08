**Send my character to Blender** sends everything your character shows to Blender in one go, on one armature. It's a
card in [Quick Actions](Quick-Actions).

<!-- SCREENSHOT: images/plugin/send-character.png | Blender with a whole character sent from the game on one armature, in its current pose -->

1. Start Blender with the add-on.
2. Under **Pose**, pick **Rest pose**, **Current pose** or **Playing animation**. Tick **Include weapons** to send them too.
3. Press **Send to Blender**.

## Good to know

- Models made for another race are reshaped for yours, and Quick Export saves them for your race only
  ([Racial scaling](Racial-Scaling)).
- **Send my character** keeps each model's link to its mod, so Quick Export still works on each one.
- Hidden parts come along hidden. Gear your other gear hides is left out.
- Sending again replaces the armature and models from your last send. Blender asks first when you've edited them.
- **Playing animation** needs an emote, idle or walk playing outside combat.
- The armature is named after **Blender armature** in the plugin's **sliders**.
