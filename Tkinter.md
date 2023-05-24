I recommend PyGame since it's much faster at drawing, but Tkinter works just fine.

## Getting Started

We'll import the library and use Tkinter for our screen.
```python
import tkinter as tk
import z3dpy as zp

# I can't be the only one laughing right
tK = tk.Tk()
canvas = tk.Canvas(width=1280, height=720, background="black")
canvas.pack()
```

Next we'll create our camera, matching the tkinter canvas.
```python
# z3dpy.Camera(x, y, z, screenWidth, screenHeight)
myCamera = zp.Camera(0, 0, 0, 1280, 720)

# Since the camera isn't going to move we can set the internal camera now
zp.SetInternalCamera(myCamera)
```

Now we load the mesh, I'll use the built-in susanne.
```python
myMesh = zp.LoadMesh("z3dpy/mesh/susanne.obj", 0, 0, 0)
```

Next comes the raster loop
```python
while True:
    for tri in zp.RasterMeshList([myMesh])
        zp.TkDrawTriangleF(tri, zp.TriangleGetNormal(tri)[2], canvas)

    # Update display afterwards
    tK.update()
    canvas.delete("all")

    # Rotate Mesh
    zp.MeshAddRot(myMesh, [1, 4, 5])
```

Final script:

```python
import tkinter as tk
import z3dpy as zp

tK = tk.Tk()
canvas = tk.Canvas(width=1280, height=720, background="black")
canvas.pack()

# z3dpy.Camera(x, y, z, screenWidth, screenHeight)
myCamera = zp.Camera(0, 0, 0, 1280, 720)

# Since the camera isn't going to move we can set the internal camera now
zp.SetInternalCamera(myCamera)

myMesh = zp.LoadMesh("z3dpy/mesh/susanne.obj", 0, 0, 0)

while True:
    for tri in zp.RasterMeshList([myMesh])
        zp.TkDrawTriangleRGBF(tri, zp.TriangleGetNormal(tri), canvas)

    # Update display afterwards
    tK.update()
    canvas.delete("all")

    # Rotate Mesh
    zp.MeshAddRot(myMesh, [1, 4, 5])
```