Paint on the 3D model in Substance 3D Painter (10.0.1 or newer) and send the textures back with one button.

**Once:** tick **Paint textures in Substance Painter** in **Settings > Editors**, press **Install Painter plugin**,
then enable it in Painter under **Python > xiv_instant_edit**.

## Steps

1. Close any other project in Painter, then press the **roller** on a model in [On Screen](On-Screen).
2. Check which textures to send back. You can add other models that share the material, such as body parts that
   share your skin.
3. Press **Send to Painter**.
4. Paint on layers above **XIV original**, and keep that layer. Without it, only your paint is sent.
5. Press **Send to game** in Painter's **XIV Instant Edit** panel.

<!-- SCREENSHOT: images/painter/project.png | Painter with the project open, the XIV original layer and the XIV Instant Edit panel -->

## Paint my skin

Paints your bare skin as one project, so a stroke can cross from one body part to the next.

1. Open **Quick Actions** and press **Open in Substance Painter** on the **Paint my skin** card.
2. Under **Parts**, tick the body parts to include. The torso is always in. Tick the head to paint across the neck.
3. Check which textures to send back, then press **Send to Painter**.
4. Paint, then press **Send to game** in Painter.

<img src="images/plugin/paint-my-skin.png" alt="The Paint my skin window: the face textures to send back, the Parts list with the head ticked, and its notes" width="620">

The parts are your smallclothes and face, whatever you wear now. Vanilla textures go into a new mod that you name in
the same window.

## Good to know

- Save the project with Painter's **File > Save**. Reopening it links it again.
- Painter projects are listed in **History**, under **Substance Painter projects**. **Open in Painter** opens one again.
- Painter starts on its own when you send, if Instant Edit finds it. Set its path in **Settings > Editors** if not.
- After an update, press **Update Painter plugin** in **Settings > Editors** if it's there, and restart Painter.
