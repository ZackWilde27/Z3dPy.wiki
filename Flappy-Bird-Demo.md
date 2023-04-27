I wrote a flappy bird game as a test of the engine, so I'll go through the code here

First we need to import z3dpy, pygame, and random

```python
import z3dpy
import pygame
import random as rand

# PyGame Stuff
pygame.init()
screen = pygame.display.set_mode((1280, 720))
clock = pygame.time.Clock()
```

We'll also need a variable for the bird's velocity

```python
birdVelocity = 0
```

Next we load our objects into the scene, I'm going to put pipes in a function so we can delete and spawn new ones whenever we want.

```python
# Use the LoadMesh function to load an OBJ file
myMeshList.append(z3dpy.LoadMesh("bird.obj", 0, 0, 5))
myMeshList.append(z3dpy.LoadMesh("plane.obj", 0, 5, 0))
# These last two are going to be replaced by the pipe pair
myMeshList.append(z3dpy.LoadMesh("plane.obj", 0, 5, 0))
myMeshList.append(z3dpy.LoadMesh("plane.obj", 0, 5, 0))
# Pipe Pair

def SpawnPipePair(z):
    myMeshList.pop()
    myMeshList.pop()
    myMeshList.append(z3dpy.LoadMesh("pipe.obj", 10, z, 5))
    myMeshList.append(z3dpy.LoadMesh("pipe.obj", 10, z - 10, 5))
    myMeshList[3].rot.z = 180 * 0.0174533

SpawnPipePair(-1)
```

Now we create our camera, fairly usual

```python
# Create our camera (x, y, z, width, height, fov, nearClip, farClip)
myCamera = z3dpy.Camera(0, 0, 3, 1280, 720, 90, 0.1, 1500)
```

Now for the draw loop. I used the custom render pipeline to achieve the same results as RasterTriangles()

```python
# Raster Loops
done = False

while not done:
    # PyGame Stuff
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            done = True
            
    clock.tick(30)
    screen.fill("black")
    
    transformed = []
    translated = []
    toProject = []
    projected = []
    for mesh in myMeshList:

        transformed = z3dpy.TransformTriangles(mesh.tris, mesh.rot, myCamera)

        for r in z3dpy.TranslateTriangles(transformed, mesh.pos, myCamera):
            if z3dpy.VectorDoP(r.normal, z3dpy.Vector(0, 0, 1)) <= 0.3:
                translated.append(r)

        projected = z3dpy.ProjectTriangles(translated, myCamera)
        projected.sort(key = z3dpy.triSort)
        
        for i in projected:
            if z3dpy.TriangleCullTest(i):
                # Draw the projected triangle to the screen, using the Z as our light direction
                z3dpy.DrawTriangleF(i, screen, max((i.normal.z + i.normal.y) / 2, 0), pygame)

    # Update display
    pygame.display.flip()

```
Now, inside this draw loop we need to add game logic.

```python
# Input
    keys = pygame.key.get_pressed()
    if keys[pygame.K_w]:
        myCamera.loc.z -= 1
    if keys[pygame.K_s]:
        myCamera.loc.z += 1

    if keys[pygame.K_e]:
        birdVelocity = -0.5

    # Locking Camera to Bird kinda
    if -myCamera.loc.y > myMeshList[0].pos.y:
        myCamera.loc.y += 0.25
    else:
        myCamera.loc.y = -myMeshList[0].pos.y
    myCamera.loc.x = myMeshList[0].pos.x

    # Gravity
    if birdVelocity < 1:
        birdVelocity += 0.04

    # Tilting Bird
    myMeshList[0].rot.z = min(max(birdVelocity, -1), 1)

    # Moving Pipe Pairs
    myMeshList[2].pos.x -= 0.2
    myMeshList[3].pos.x -=  0.2
    if myMeshList[2].pos.x <= -8:
        SpawnPipePair(rand.random() * 3 + 1)
    
    if myMeshList[0].pos.y < myMeshList[1].pos.y - 1 or birdVelocity < 0:
        myMeshList[0].pos.y += birdVelocity
    else:
        myMeshList[0].pos.y = myMeshList[1].pos.y - 1
```
So the finished draw loop looks like this

```python
while not done:
    # PyGame Stuff
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            done = True
            
    clock.tick(30)
    screen.fill("black")

    # Input
    keys = pygame.key.get_pressed()
    if keys[pygame.K_w]:
        myCamera.loc.z -= 1
    if keys[pygame.K_s]:
        myCamera.loc.z += 1

    if keys[pygame.K_e]:
        birdVelocity = -0.5

    # Locking Camera to Bird kinda
    if -myCamera.loc.y > myMeshList[0].pos.y:
        myCamera.loc.y += 0.25
    else:
        myCamera.loc.y = -myMeshList[0].pos.y
    myCamera.loc.x = myMeshList[0].pos.x

    # Gravity
    if birdVelocity < 1:
        birdVelocity += 0.04

    # Tilting Bird
    myMeshList[0].rot.z = min(max(birdVelocity, -1), 1)

    # Moving Pipe Pairs
    myMeshList[2].pos.x -= 0.2
    myMeshList[3].pos.x -=  0.2
    if myMeshList[2].pos.x <= -8:
        SpawnPipePair(rand.random() * 3 + 1)
    
    if myMeshList[0].pos.y < myMeshList[1].pos.y - 1 or birdVelocity < 0:
        myMeshList[0].pos.y += birdVelocity
    else:
        myMeshList[0].pos.y = myMeshList[1].pos.y - 1
    
    transformed = []
    translated = []
    toProject = []
    projected = []
    for mesh in myMeshList:

        transformed = z3dpy.TransformTriangles(mesh.tris, mesh.rot, myCamera)

        for r in z3dpy.TranslateTriangles(transformed, mesh.pos, myCamera):
            if z3dpy.VectorDoP(r.normal, z3dpy.Vector(0, 0, 1)) <= 0.3:
                translated.append(r)

        projected = z3dpy.ProjectTriangles(translated, myCamera)
        projected.sort(key = z3dpy.triSort)
        
        for i in projected:
            if z3dpy.TriangleCullTest(i):
                # Draw the projected triangle to the screen, using the Z as our light direction
                z3dpy.DrawTriangleF(i, screen, max((i.normal.z + i.normal.y) / 2, 0), pygame)

    # Update display
    pygame.display.flip()
```

That's the code for flappy bird, there's no built-in functions for collision just yet, but I have ideas for how it could be implemented.