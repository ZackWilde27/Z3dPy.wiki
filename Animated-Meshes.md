# z3dpy.AniMesh(frameList, vPos)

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

enemy = z3dpy.Thing([myAnim], [15, 30, 0])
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