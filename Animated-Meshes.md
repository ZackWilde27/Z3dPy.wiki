# z3dpy.Mesh(list_of_lists_of_triangles, vPos)

Animated meshes are just meshes with a non -1 frame number, and a list of frames

```python
# For OBJs, remove the frame number from the name. anim1, anim2, etc. becomes anim.obj
myAniMesh = zp.LoadAniMesh("directory_to_obj_sequence.obj")

print(myAniMesh.frame)
```

<br>

## Creating

First, export as an OBJ Sequence.

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/443962a3-db46-4b37-a1f2-a321c51ebfc3)


With Blender, each frame of the timeline is exported as an OBJ, it doesn't matter how it was animated or made, since it's all vertex animation.

OBJ sequences are supported but I heavily recommend storing it in an Animated OBJ file.

Much cleaner

![Screenshot 2023-11-26 113326](https://github.com/ZackWilde27/Z3dPy/assets/115175938/dc8a0672-ee52-4f4b-b1b1-b9c9a2423f14)

Much smaller

![Screenshot 2023-11-26 113345](https://github.com/ZackWilde27/Z3dPy/assets/115175938/e53beec9-855f-4ab3-89e3-8af0d1d36554) ![Screenshot 2023-11-26 113352](https://github.com/ZackWilde27/Z3dPy/assets/115175938/ea516b37-1189-42f5-a6d0-a7af4bd718ff)


LoadAniMesh() will automatically convert OBJ sequences to AOBJs, with a printed message about it, but I've also included a separate script for converting.


<br>

## Loading

To load these, call LoadAniMesh() and remove the number from the name

```python
myAnim = z3dpy.LoadAniMesh("mesh/anim.obj")

enemy = z3dpy.Thing([myAnim], [15, 30, 0])
```

To get the animations to play, the frame counter needs to be incremented during the draw loop.

```python
@myWindow.event
def on_draw:
    # Render 3D
    triangles = [pyglet.shapes.Triangle(tri[0][0], tri[0][1], tri[1][0], tri[1][1], tri[2][0], tri[2][1], color=zp.VectorFloor(zp.TriGetColour(tri)), batch=myBatch) for tri in zp.Render()]

    myWindow.clear()
    myBatch.draw()

    myAnim.frame += 1

    # or

    # ThingIncFrames() will increment the frame counter for all animeshes in a thing.
    z3dpy.ThingIncFrames(enemy)

```