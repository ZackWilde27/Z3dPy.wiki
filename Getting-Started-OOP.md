# OOP Getting Started
<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Getting-Started">Docs for function version can be found here</a>
# Installation Guide

First, copy the z3dpyOOP.py file and the engine folder into your script's directory and import it with
```python
import z3dpyOOP as z
```

Next, you'll need some kind of screen to draw to, I recommend PyGame.

# Spinning Demo
We'll import the engine and use PyGame for our screen.

```python
import z3dpOOP as z
import pygame

# Just some PyGame stuff
pygame.init()
screen = pygame.display.set_mode((1280, 720))
clock = pygame.time.Clock()
```

Next we create our camera object. width and height should match the output screen

```python
# Create our camera (x, y, z, width, height)
myCamera = z.Camera(0, 0, 0, 1280, 720)
```

There are many different functions to raster triangles, since there is only one object, we can use RasterMesh()

```python
# Use the LoadMesh function to load an OBJ file (filename, x, y, z)
myMesh = z.LoadMesh("engine/mesh/susanne.obj", 0, 0, 2)

# This is done automatically with RasterThings() and RasterMeshList(), but not when rastering individual items
z.SetInternalCamera(myCamera)

tris = z.RasterMesh(myMesh, myCamera)

# Individual meshes are not sorted automatically either
tris.sort(key = z.triSort)

for tri in tris:
    # My library has handy functions for drawing to a PyGame screen
    # RGBF will take a normalized vector an turn it into colour
    z.DrawTriangleRGBF(tri, screen, tri.normal, pygame)

    # Flat shading instead
    # Placing the light source in the middle of +Z and -Y
    #z.DrawTriangleF(tri, screen, (tri.normal.z + -tri.normal.y) / 2, pygame)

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

    z.SetInternalCamera(myCamera)

    tris = z.RasterMesh(myMesh, myCamera)

    tris.sort(key = z.triSort)
    
    for tri in tris:

        z.DrawTriangleRGBF(tri, screen, tri.normal, pygame)

    pygame.display.flip()
    
    # Rotate mesh
    myMesh.rot.x += 1 
    myMesh.rot.y += 4
    myMesh.rot.z += 3
```
and that's all you need, now you should have a spinning monkey in front of you. This is the best quality GIF I could make.
![example](https://user-images.githubusercontent.com/115175938/235257884-063d22ae-835d-45e8-8036-5a4bb22a548c.gif)
<br>
Everything is coloured with it's normal direction, so X is red, Y is green, Z is blue.
<br> 
To do flat shading, isolate one of these axis to shade accordingly.