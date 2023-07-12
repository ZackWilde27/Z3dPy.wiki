# z3dpy.AniMesh(frameList, x, y, z)

<br>

## Creating

With Blender, each frame of the timeline is exported as an OBJ, it doesn't matter how it was animated or made, since it's all vertex animation.

<br>

## Loading

Exporting OBJs as an animation will create a file for each frame.

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/a2a49455-83d6-42ce-a71e-01df490d6432)

To load these, call LoadAnimMesh() and remove the number from the name

```python
myAnim = z3dpy.LoadAnimMesh("mesh/anim.obj")

enemy = z3dpy.Thing([myAnim], 15, 30, 0)
```

To get the animations to play, the frame counter needs to be incremented during the draw loop.

```python

while True:
    # Render 3D
    for tri in z3dpy.Raster():
        z3dpy.PgDrawTriFL(tri, screen, pygame)

    pygame.display.flip()

    # ThingIncFrames() will increment the frame counter for all animMeshes in a thing.
    z3dpy.ThingIncFrames(enemy)

```

<br>

## AI

Inspired by Doom, AI can be handled by setting functions and creating loop points.

```python
def AI():
    if z3dpy.DistanceBetweenVectors(z3dpy.ThingGetPos(myCharacter), z3dpy.ThingGetPos(enemy)) < 50:
        z3dpy.AnimMeshSetFrame(myAnim, 6)
        # Your code here

z3dpy.AnimMeshSetFrameFunc(myAnim, 4, AI)

# Frame 5 will loop back to 1, if AI didn't skip it.
z3dpy.AnimMeshSetFrameNext(myAnim, 5, 1)
```

I wrote this example assuming that frame 1-5 is a walk animation, and 6+ is an attack animation or something