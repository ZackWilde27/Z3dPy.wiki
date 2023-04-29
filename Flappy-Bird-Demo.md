I wrote a flappy bird game as a test of the engine, so I'll go through the code here. All the OBJs for this can be downloaded from the repo's example folder


First we need to import z3dpy, pygame, and random. then initialize some stuff

```python
import z3dpy
import pygame
import random as rand

# PyGame Stuff
pygame.init()
screen = pygame.display.set_mode((1280, 720))
clock = pygame.time.Clock()

birdVelocity = 0
```

Next we load our objects into the scene, putting the pipes in a function for spawning more later.

```python
myMeshList = []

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

Now, because our game is third person we need to set our camera to look at our character, this can be done by setting the camera's target to our character's location

```python
# Create our camera (x, y, z, width, height, fov, nearClip, farClip)
myCamera = z3dpy.Camera(0, 0, 3, 1280, 720, 90, 0.1, 1500)
```

Now for the draw loop, just using the standard RasterTriangles()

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
    
    for tri in z3dpy.RasterTriangles(myMeshList, myCamera):
        # Flat shading based on both Y and Z normal, to simulate an angled light source
        z3dpy.DrawTriangleF(tri, screen, max((tri.normal.z + tri.normal.y) / 2, 0), pygame)

    # Update display
    pygame.display.flip()

```
Inside this loop, before rendering the screen, we need to add game logic.

```python
# Input
keys = pygame.key.get_pressed()

if keys[pygame.K_e]:
    birdVelocity = -0.5

# Locking Camera to Bird kinda
if myCamera.y > myMeshList[0].pos.y:
    myCamera.y -= 0.25
else:
    myCamera.y = myMeshList[0].pos.y
myCamera.x = myMeshList[0].pos.x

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
    
# Moving the bird by it's velocity, if we're not on the ground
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

    if keys[pygame.K_e]:
        birdVelocity = -0.5

    # Locking Camera to Bird kinda
    if myCamera.y > myMeshList[0].pos.y:
        myCamera.y -= 0.25
    else:
        myCamera.y = myMeshList[0].pos.y
    myCamera.x = myMeshList[0].pos.x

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

    # Lastly, we render the screen
    for tri in z3dpy.RasterTriangles(myMeshList, myCamera):
        # Flat shading based on both Y and Z normal, to simulate an angled light source
        z3dpy.DrawTriangleF(tri, screen, max((tri.normal.z + tri.normal.y) / 2, 0), pygame)

    # Update display
    pygame.display.flip()
```

![bird](https://user-images.githubusercontent.com/115175938/235061670-09c9c458-cecc-457f-8ff2-cdd33f3a8b11.gif)