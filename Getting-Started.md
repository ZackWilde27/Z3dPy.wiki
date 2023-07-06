# Getting Started

![example](https://user-images.githubusercontent.com/115175938/235257884-063d22ae-835d-45e8-8036-5a4bb22a548c.gif)

We'll import the engine and use pygame for our screen.

```python
import z3dpy as zp
import pygame

# Initialize PyGame
pygame.init()
clock = pygame.time.Clock()
```

In 0.2.6+, the screenSize is now global instead of inside cameras.
Use PgScreen() to automatically set the size while setting display mode.

```python
# PgScreen(width, height, bgCol, pygame)
screen = zp.PgScreen(1280, 720, "black", pygame)

# It's equivalent to this:
screen = pygame.display.set_mode((1280, 720))
screen.fill("black")
zp.screenSize = (1280, 720)

```

Next create a camera, with the desired location

```python
# Create our camera (x, y, z)
myCamera = zp.Cam(0, 0, 0)
```

Now load a mesh to draw, I'll use the built-in susanne.

```python
# Use the LoadMesh function to load an OBJ file (filename, *x, *y, *z, *sclX, *sclY, *sclZ)
myMesh = zp.LoadMesh("z3dpy/mesh/susanne.obj", 0, 0, 2)
# Z is forward in this case, so it's placed in front of the camera
```

Rendering in Z3dPy is done in 3 steps:
- Set the internal camera
- Raster the meshes
- Draw the triangles

Rastering and Drawing have different functions for certain use-cases

```python
# Set the internal camera
zp.SetInternalCam(myCamera)

# Rastering
for tri in zp.RasterMeshList([myMesh]):
    # Drawing Triangles
    zp.PgDrawTriF(tri, 1.0, screen, pygame)
```

In this case, I want the colour of the triangle to represent it's normal value:

```python
for tri in zp.RasterMeshList([myMesh]):
    normal = zp.TriGetNormal(tri)
    zp.PgDrawTriRGBF(tri, normal, screen, pygame)
```

Lastly, chuck it in a loop.

```python
# This only needs to be done per frame if the camera's going to move.
zp.SetInternalCam(myCamera)

while True:

    # Clear the screen before drawing
    screen.fill("black")
    
    for tri in zp.RasterMeshList([myMesh], myCamera):

        zp.PgDrawTriRGBF(tri, zp.TriGetNormal(tri), screen, pygame)

    pygame.display.flip()
    
    # Rotate mesh
    # MeshAddRot(mesh, vector)
    zp.MeshAddRot(myMesh, [1, 4, 3])
```

Final Script:

```python
import z3dpy as zp
import pygame

# Just some PyGame stuff
pygame.init()
screen = zp.PgScreen(1280, 720, "black", pygame)
clock = pygame.time.Clock()

# Create our camera (x, y, z)
myCamera = zp.Cam(0, 0, 0)

# Use the LoadMesh function to load an OBJ file
myMesh = zp.LoadMesh("z3dpy/mesh/susanne.obj", 0, 0, 2)

zp.SetInternalCam(myCamera)

while True:
    # more PyGame stuff to prevent freezing
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()

    screen.fill("black")
    
    for tri in zp.RasterMeshList([myMesh]):

        zp.PgDrawTriRGBF(tri, zp.TriGetNormal(tri), screen, pygame)

    pygame.display.flip()
    
    zp.MeshAddRot(myMesh, [1, 4, 3])
```