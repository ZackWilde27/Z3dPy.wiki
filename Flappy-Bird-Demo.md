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

We could create a list of meshes and use the RasterMeshList() function, but I'm going to use Things instead.

Objects in Z3dPy are called "Things" and they can hold multiple meshes, support collisions, and have a global location and rotation.

To make it easier to read, I'll be putting each mesh in a variable before creating the Thing object.

Things are especially useful for the bird, because we can use two different meshes with different colours

```python
myList = []

# Use the LoadMesh function to load an OBJ file
birdBody = z3dpy.LoadMesh("bird.obj", 0, 0, 0)
birdBeak = z3dpy.LoadMesh("beak.obj", 0, 0, 0)

birdBody.setColour(255, 214, 91)
birdBeak.setColour(255, 10, 18)

# We can group two meshes with different colours into one Thing
bird = z3dpy.Thing([birdBody, birdBeak], 0, 0, 5)
myList.append(bird)

planeMesh = z3dpy.LoadMesh("plane.obj", 0, 0, 0)

plane = z3dpy.Thing([planeMesh], 0, 5, 0)
myList.append(plane)

# These last two are going to be replaced by the pipe pair
myList.append(z3dpy.Thing([planeMesh], 0, 5, 0))
myList.append(z3dpy.Thing([planeMesh], 0, 5, 0))

pipeMesh = z3dpy.LoadMesh("pipe.obj", 0, 0, 0)
# Setting the colour to green
pipeMesh.SetColour(0, 255, 0)

# Pipe Pair
def SpawnPipePair(z):
    myList.pop()
    myList.pop()
    myList.append(z3dpy.Thing([pipeMesh], 10, z, 5))
    myList.append(z3dpy.Thing([pipeMesh], 10, z - 10, 5))
    myList[3].rot.z = 180

SpawnPipePair(-1)
```

Now, because our game is third person we need to set our camera to look at our character, this can be done by setting the camera's target to our character's location

```python
# Create our camera (x, y, z, width, height, fov, nearClip, farClip)
myCamera = z3dpy.Camera(0, 0, 3, 1280, 720, 90, 0.1, 1500)

myCamera.target = bird.pos
```

Now for the draw loop, using the RasterThings() function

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
    
    for tri in z3dpy.RasterThings(myList, myCamera):
        # Flat shading based on both Y and Z normal, to simulate an angled light source 
        # DrawTriangleS() will use the triangle's colour with the flat shading.
        z3dpy.DrawTriangleS(tri, screen, max((tri.normal.z + tri.normal.y) / 2, 0), pygame)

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
    myCamera.y = bird.pos.y
myCamera.x = bird.pos.x

# Gravity
if birdVelocity < 1:
    birdVelocity += 0.04

# Tilting Bird
bird.rot.z = min(max(birdVelocity, -1), 1)

# Moving Pipe Pairs
myList[2].pos.x -= 0.2
myList[3].pos.x -=  0.2
if myList[2].pos.x <= -8:
    SpawnPipePair(rand.random() * 3 + 1)
    
# Moving the bird by it's velocity, if we're not on the ground
if bird.pos.y < myMeshList[1].pos.y - 1 or birdVelocity < 0:
    bird.pos.y += birdVelocity
else:
    bird.pos.y = myMeshList[1].pos.y - 1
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
    bird.rot.z = min(max(birdVelocity, -1), 1)

    # Moving Pipe Pairs
    myList[2].pos.x -= 0.2
    myList[3].pos.x -=  0.2
    if myList[2].pos.x <= -8:
        SpawnPipePair(rand.random() * 3 + 1)
    
    if bird.pos.y < myMeshList[1].pos.y - 1 or birdVelocity < 0:
        bird.pos.y += birdVelocity
    else:
        bird.pos.y = plane.pos.y - 1


    for tri in z3dpy.RasterThings(myList, myCamera):

        z3dpy.DrawTriangleS(tri, screen, max((tri.normal.z + tri.normal.y) / 2, 0), pygame)

    # Update display
    pygame.display.flip()
```

![bird](https://user-images.githubusercontent.com/115175938/235061670-09c9c458-cecc-457f-8ff2-cdd33f3a8b11.gif)