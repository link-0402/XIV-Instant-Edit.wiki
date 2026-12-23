Most gear is made once, often for Hyur Midlanders (`c0201`), and reshaped by the game for other races. Racial
scaling sends it to Blender and Painter already reshaped for your character's race.

Turn it on under the plugin's **sliders > Model import > Apply racial scaling for model import**.
[Send my character to Blender](Sending-Your-Character-to-Blender) always uses it.

<!-- SCREENSHOT: images/blender/racial-scaling-compare.png | The same c0201 top imported without and with racial scaling, next to the character's face -->

## Exporting reshaped gear

Other races load the original file, so reshaped gear can't go back into it. Pick **Save as c0801 Model** (your
race's number) as the export target instead, so only your race loads it.

To change the gear for every race, import it with racial scaling off.

## Reshaping in Blender

**Tools > Apply Racial Scaling...** reshapes selected meshes from one race to another. The plugin must be running.
