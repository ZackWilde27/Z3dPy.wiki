I recommend PyGame since it's much faster at drawing, but Tkinter works just fine.

# Getting Started

We'll import the library and use Tkinter for our screen.
```python
import tkinter as tk
import z3dpy as zp

root = tk.Tk()
canvas = tk.Canvas(width=1280, height=720, background="black")
canvas.pack()
```

Next create a camera, matching the tkinter canvas.
```python
# z3dpy.Camera(x, y, z, screenWidth, screenHeight)
myCamera = zp.Camera(0, 0, 0, 1280, 720)
```

Now load a mesh to draw, I'll use the built-in susanne.
```python
# LoadMesh(filename, x, y, z)
myMesh = zp.LoadMesh("z3dpy/mesh/susanne.obj", 0, 0, 2)
```

<br>

Rendering 3D in Z3dPy takes 3 steps:
- Set the internal camera
- Rastering
- Drawing Triangles

Rastering and Drawing have different functions for certain use-cases

```python
# Set the internal camera
zp.SetInternalCamera(myCamera)

# Rastering
for tri in zp.RasterMeshList([myMesh]):
    # Drawing Triangles
    zp.TkDrawTriF(tri, 1.0, canvas)
```

In this case, I want the colour of the triangle to represent it's normal value:

```python
for tri in zp.RasterMeshList([myMesh]):
    normal = zp.TriGetNormal(tri)
    zp.TkDrawTriRGBF(tri, normal, canvas)
```

<br>

Lastly, chuck it in a loop:
```python
# Since the camera isn't going to move we can set the internal camera outside the loop
zp.SetInternalCamera(myCamera)

while True:
    # Render 3D
    for tri in zp.RasterMeshList([myMesh]):
        zp.TkDrawTriRGBF(tri, zp.TriGetNormal(tri), canvas)

    # Update display afterwards
    root.update()
    # Clear the screen for the next loop
    canvas.delete("all")

    # Rotate Mesh
    # MeshAddRot(mesh, vector)
    zp.MeshAddRot(myMesh, [1, 4, 5])
```

Final script:

```python
import tkinter as tk
import z3dpy as zp

root = tk.Tk()
canvas = tk.Canvas(width=1280, height=720, background="black")
canvas.pack()

# z3dpy.Camera(x, y, z, screenWidth, screenHeight)
myCamera = zp.Camera(0, 0, 0, 1280, 720)

# Since the camera isn't going to move we can set the internal camera outside the loop
zp.SetInternalCamera(myCamera)

# LoadMesh(filename, x, y, z)
myMesh = zp.LoadMesh("z3dpy/mesh/susanne.obj", 0, 0, 2)

while True:
    # Render 3D
    for tri in zp.RasterMeshList([myMesh]):
        zp.TkDrawTriRGBF(tri, zp.TriGetNormal(tri), canvas)

    # Update display afterwards
    root.update()
    canvas.delete("all")

    # Rotate Mesh
    zp.MeshAddRot(myMesh, [1, 4, 5])
```