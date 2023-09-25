I was originally planning on making my own map editor, but Blender is not only free but a pretty good editor.

*Experimental*<br>
Right now it's more of a tool for placing stuff, though I am planning on adding more to it as time goes on.

## Installing

Download z3dpyBlenderAddon.py, then inside Blender install it through<br>Edit->Preferences->Add-ons->Install

Start searching "z3dpy" in the list of addons to find and enable the addon

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/061fcc66-15fb-42b9-91a5-456c35771e62)

## Using

At the top left, you should now have a Z3dPy Button

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/fddfd6a7-539c-45fb-bd22-c46096e68770)


### Refresh Script
takes all the objects in your scene and writes it out to be placed in your script.

The result will be written to an internal text file called z3dpyScript

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/04322350-321c-477b-abc6-28419253ac55)

<br>

### Export Meshes
For each mesh, reset it's transform (as well as any things it's attached to), export it as OBJ, and move everything back.

This function expects that you have a mesh folder in the same place as your .blend file. I'd recommend creating a blend file right next
to your actual script.

<br>

### Documentation
Brings you to this webpage

<br>

Representation of how the axis are translated from Blender coordinates to Z3dPy coordinates

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/fe54b408-49e2-49c8-acff-6caef195e22d)

Things are an empty with Meshes parented to it.

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/f4a30d26-eff5-4a45-8245-ea082cb7c3c2)




