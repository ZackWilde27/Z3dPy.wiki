I recommend PyGame since it's much faster at drawing, but Tkinter works just fine.

# Getting Started

We'll import the library and use Tkinter for our screen.
```python
import tkinter as tk
import z3dpy as zp

root = tk.Tk()
```

In 0.2.6+ screenSize is now global instead of inside cameras. Use TkScreen() to automatically set the screenSize while creating the canvas.

```python
canvas = zp.TkScreen(1280, 720, "black", tk)

# It's equivalent to:
canvas = tk.Canvas(width=1280, height=720, background="black")
canvas.pack()
zp.screenSize = (1280, 720)
```

Next create a camera, with the desired location.
```python
# z3dpy.Cam(x, y, z)
myCamera = zp.Cam(0, 0, 0)
```

Now load a mesh to draw, I'll use the built-in susanne.
```python
# LoadMesh(filename, *x, *y, *z, *sclX, *sclY, *sclZ)
myMesh = zp.LoadMesh("z3dpy/mesh/susanne.obj", 0, 0, 2)
# Z is forward in this case, so it's placed in front of the camera
```

<br>

Rendering 3D in Z3dPy takes 3 steps:
- Set the internal camera
- Rastering
- Drawing Triangles

Rastering and Drawing have different functions for certain use-cases

```python
# Set the internal camera
zp.SetInternalCam(myCamera)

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
zp.SetInternalCam(myCamera)

while True:
    # Clear the screen
    canvas.delete("all")

    # Render 3D
    for tri in zp.RasterMeshList([myMesh]):
        zp.TkDrawTriRGBF(tri, zp.TriGetNormal(tri), canvas)

    # Update display afterwards
    root.update()

    # Rotate Mesh
    # MeshAddRot(mesh, vector)
    zp.MeshAddRot(myMesh, [1, 4, 5])
```

Final script:

```python
import tkinter as tk
import z3dpy as zp

root = tk.Tk()
canvas = zp.TkScreen(1280, 720, "black", tk)

# z3dpy.Camera(x, y, z)
myCamera = zp.Cam(0, 0, 0)

# Since the camera isn't going to move we can set the internal camera outside the loop
zp.SetInternalCam(myCamera)

# LoadMesh(filename, *x, *y, *z, *sclX, *sclY, *sclZ)
myMesh = zp.LoadMesh("z3dpy/mesh/susanne.obj", 0, 0, 2)

while True:
    # Clear the screen
    canvas.delete("all")

    # Render 3D
    for tri in zp.RasterMeshList([myMesh]):
        zp.TkDrawTriRGBF(tri, zp.TriGetNormal(tri), canvas)

    # Update display afterwards
    root.update()
    
    # Rotate Mesh
    zp.MeshAddRot(myMesh, [1, 4, 5])
```