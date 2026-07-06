# Pitch Project

Start with Landscape mode (shift+2) and crate a large enough space to fit the scene, in this case a big field.

Next in Landscape mode, do some sculpting to give it variety with hills instead of a flat square.

I then used the smooth tool to make it look more natural and then used the Unreal Fab library to find assets to use.

I applied a grass material instance to the landscape and had to edit the blueprint for the material parent asset to add a parameter node in order to change it to red.

Specifically, find the base color node and it should RGB output to a multiply node. Add an extra multiply between them with the RGB in A slot and B slot is connected to the parameter node. Change the param node to your color of choice.

I used Fab to find asphalt material in order to create odd looking stone roads sinking into the terrain as they fit an otherworldy feel. It is just cubes shaped with the material.

Next I used Foliage mode (shift+3) with Fab trees that look very old so the world looks like it has existed for a long period. Add the trees to the foliage list on the left and start painting them like you sculpted the landscape. Put the brush density to something low (I used .0001) to make it look spread out.

You have now created a simple scene like mine.