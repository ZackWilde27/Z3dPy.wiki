# Installation Guide
My library does not come with a display, so you'll need Pygame, or Tkinter or something

Then, copy the z3dpy.py file into your script's directory and import it with
```python
import z3dpy as zp
```

# Getting Started

This tutorial will result in a rotating model in front of the camera.

We'll import the engine and use pygame for our screen.

```python
import z3dpy as zp
import pygame

# Just some PyGame stuff
pygame.init()
screen = pygame.display.set_mode((1280, 720))
clock = pygame.time.Clock()
```

Next we create our camera object. width and height should match the output screen

```python
# Create our camera (x, y, z, width, height)
myCamera = zp.Camera(0, 0, 0, 1280, 720)
```

Now we load our mesh, I'll use the built-in susanne

```python
# Use the LoadMesh function to load an OBJ file (filename, x, y, z)
myMesh = zp.LoadMesh("engine/mesh/susanne.obj", 0, 0, 2)
# Z is forward in this case, so it's placed in front of the camera
```

Basic Rastering with Z3dPy takes 3 steps:
- Set the internal camera
- Raster the meshes
- Draw the triangles

The drawing stage has several different functions depending on the desired shading.

```python
# Set Internal Camera
zp.SetInternalCamera(myCamera)

# Raster the meshes
for tri in zp.RasterMeshList([myMesh]):

    # Draw the triangles
    zp.PgDrawTriangleRGBF(tri, zp.TriangleGetNormal(tri), screen, pygame)

# Also update the display afterwards
pygame.display.flip()
```

That is enough to draw one frame, next is to chuck it in a loop.

```python
# This only needs to be done per frame if the camera's going to move.
zp.SetInternalCamera(myCamera)

# Raster Loop
done = False

while not done:
    # more PyGame Stuff
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            done = True    
    clock.tick(30)
    screen.fill("black")
    
    for tri in zp.RasterMeshList([myMesh], myCamera):

        zp.PgDrawTriangleRGBF(tri, zp.TriangleGetNormal(tri), screen, pygame)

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
screen = pygame.display.set_mode((1280, 720))
clock = pygame.time.Clock()

# Create our camera (x, y, z, width, height)
myCamera = zp.Camera(0, 0, 0, 1280, 720)

# Use the LoadMesh function to load an OBJ file (filename, x, y, z)
myMesh = zp.LoadMesh("engine/mesh/susanne.obj", 0, 0, 2)

zp.SetInternalCamera(myCamera)

# Raster Loop
done = False

while not done:
    # more PyGame Stuff
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            done = True    
    clock.tick(30)
    screen.fill("black")
    
    for tri in zp.RasterMeshList([myMesh]):

        zp.PgDrawTriangleRGBF(tri, zp.TriangleGetNormal(tri), screen, pygame)

    pygame.display.flip()
    
    zp.MeshAddRot(myMesh, [1, 4, 3])
```
and that's all you need, now you should have a spinning monkey in front of you. Don't mind the dithering, it's a GIF
![example](https://user-images.githubusercontent.com/115175938/235257884-063d22ae-835d-45e8-8036-5a4bb22a548c.gif)
<br>
Everything is coloured with it's normal direction, so X is red, Y is green, Z is blue.

<br> 
To do flat shading, isolate one of these axis to shade accordingly.
