# Installation Guide
My library does not come with a display, so you'll need Pygame, or Tkinter or something

Then, copy the z3dpy.py file into your script's directory and import it with
```python
import z3dpy as zp
```

# Spinning Demo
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
```

Drawing to the screen is as simple as RasterMeshList() followed by one of the DrawTriangle() functions

```python
for tri in zp.RasterMeshList([myMesh], myCamera):

    # Y and Z of triangle normals are flipped
    zp.PygDrawTriangleRGBF(tri, zp.VectorMul(zp.TriangleGetNormal(tri) [1, -1, -1]), screen, pygame)

    # Flat shading instead
    #zp.PygDrawTriangleF(tri, -zp.TriangleGetNormal(tri)[2], screen, pygame)

# Update display afterwards
pygame.display.flip()
```

Now all that's left is defining our draw loop

```python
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

        zp.PygDrawTriangleRGBF(tri, zp.VectorMul(zp.TriangleGetNormal(tri) [1, -1, -1]), screen, pygame)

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

        zp.PygDrawTriangleRGBF(tri, zp.VectorMul(zp.TriangleGetNormal(tri) [1, -1, -1]), screen, pygame)

    pygame.display.flip()
    
    zp.MeshAddRot(myMesh, [1, 4, 3])
```
and that's all you need, now you should have a spinning monkey in front of you. This is the best quality GIF I could get.
![example](https://user-images.githubusercontent.com/115175938/235257884-063d22ae-835d-45e8-8036-5a4bb22a548c.gif)
<br>
Everything is coloured with it's normal direction, so X is red, Y is green, Z is blue.

<br> 
To do flat shading, isolate one of these axis to shade accordingly.
