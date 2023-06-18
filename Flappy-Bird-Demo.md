I wrote a flappy bird game as a test of the engine, so I'll go through the code here. The final script can be found in the examples folder.

<br>

So, set up a project like normal, except we'll need random.

```python
import z3dpy as zp
import pygame
import random as rand

# PyGame Stuff
pygame.init()
screen = pygame.display.set_mode((1280, 720))
clock = pygame.time.Clock()

# Camera(x, y, z, width, height)
myCamera = zp.Camera(0, 0, 3, 1280, 720)
```

I've found that moving the camera is good enough, so I'll leave it facing forwards.

<br>

Next we create all the Things.

"Things" in Z3dPy are objects in the game world, they can hold multiple meshes, support physics/collisions, and since each mesh can have a position and rotation, it's like a global vs relative transform.

To make objects with multiple colours, split up the mesh into pieces, colour them separately, then combine them into a Thing.

```python
# Use the LoadMesh function to load an OBJ file
birdBody = zp.LoadMesh("mesh/bird.obj")
birdBeak = zp.LoadMesh("mesh/beak.obj")

# Set the colour of each part
zp.MeshSetColour(birdBody, [255, 214, 91])
zp.MeshSetColour(birdBeak, [255, 10, 18])

# Group them into one Thing
bird = zp.Thing([birdBody, birdBeak], 0, 0, 5)

# Add the bird to render queue
zp.AddThing(bird)

```

To enable physics for our bird, give it a physics body with:

```python
zp.ThingSetupPhysics(bird)
```

Now we define the rest of our objects

```python
# Ground

planeMesh = zp.LoadMesh("plane.obj")

plane = zp.Thing([planeMesh], 0, 5, 0)

zp.AddThing(plane)

# Pipe

pipeMesh = zp.LoadMesh("pipe.obj")
otherPipeMesh = zp.LoadMesh("pipe.obj")
zp.MeshSetRot(otherPipeMesh, [0, 0, 180])

# Setting the colour to green
zp.MeshSetColour(pipeMesh, [0, 255, 0])
zp.MeshSetColour(pipMesh, [0, 255, 0])

pipe = zp.Thing([pipeMesh, otherPipeMesh], 10, 0, 5)

zp.AddThing(pipe)

# Pipe Pair
def ResetPipePair(z):
    zp.ThingSetPos(pipe, [10, z, 5]))

ResetPipePair(-1)
```

Now for the draw loop, using the Raster() function, making sure to include HandlePhysics() for our bird

```python
# Raster Loop

while True:
    # PyGame Stuff
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            
    clock.tick(30)
    # Filling with a sky colour
    screen.fill("#88E5FF")

    # HandlePhysics(thingList, floorHeight)
    zp.HandlePhysics([bird], 5)

    # Make sure the camera continues looking forward when it moves
    zp.CameraSetTargetVector(myCamera, [0, 0, 1])

    zp.SetInternalCamera(myCamera)
    
    # Draw the screen
    for tri in zp.Raster():
        # DrawTriS() will use the lighting angle given to "shade" the triangle with it's colour.
        normal = zp.TriGetNormal(tri)
        zp.PgDrawTriS(tri, max((normal[2] + normal[1]) / 2, 0), screen, pygame)

    # Update display
    pygame.display.flip()

```
Inside this loop, before rendering the screen, we need to add game logic.

```python
# Input
keys = pygame.key.get_pressed()

# Jumping
if keys[pygame.K_e]:
    zp.ThingSetVelocityY(bird, -12)

zp.HandlePhysics([bird], 5)

# Locking Camera to Bird kinda
if zp.CameraGetPos(myCamera)[1] > zp.ThingGetPos(bird)[1]:
    zp.CameraSubPos(myCamera, [0, 0.25, 0])
else:
    zp.CameraSetPosY(zp.ThingGetPosY(bird))
zp.CameraSetPosX(myCamera, zp.ThingGetPosX(bird))

# Tilting Bird
zp.ThingSetRot(bird, [0, 0, min(zp.ThingGetVelocityY(bird) * 2, 40)])

# Moving Pipe Pairs
zp.ThingSubPos(pipe, [0.2, 0, 0])
if myList[2].pos.x <= -8:
    SpawnPipePair(rand.random() * 3 + 1)
```

Final Script:

```python
import pygame
import z3dpy as zp
import random as rand

# PyGame Stuff
pygame.init()
screen = pygame.display.set_mode((1280, 720))
clock = pygame.time.Clock()

myCamera = zp.Camera(0, 0, 0, 1280, 720)

# Use the LoadMesh function to load an OBJ file
birdBody = zp.LoadMesh("mesh/bird.obj")
birdBeak = zp.LoadMesh("mesh/beak.obj")

# Set the colour of each part
zp.MeshSetColour(birdBody, [255, 214, 91])
zp.MeshSetColour(birdBeak, [255, 10, 18])

# Group them into one Thing
bird = zp.Thing([birdBody, birdBeak], 0, 0, 5)

zp.AddThing(bird)

zp.ThingSetupPhysics(bird)

# Ground

planeMesh = zp.LoadMesh("plane.obj")

plane = zp.Thing([planeMesh], 0, 5, 0)

zp.AddThing(plane)

# Pipe

pipeMesh = zp.LoadMesh("pipe.obj")
otherPipeMesh = zp.LoadMesh("pipe.obj")
zp.MeshSetRot(otherPipeMesh, [0, 0, 180])

# Setting the colour to green
zp.MeshSetColour(pipeMesh, [0, 255, 0])
zp.MeshSetColour(pipMesh, [0, 255, 0])

pipe = zp.Thing([pipeMesh, otherPipeMesh], 10, 0, 5)

zp.AddThing(pipe)

# Pipe Pair
def ResetPipePair(z):
    zp.ThingSetPos(pipe, [10, z, 5]))

ResetPipePair(-1)

# Raster Loops
done = False

while not done:
    # PyGame Stuff
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            done = True
            
    clock.tick(30)
    # Filling with a sky colour
    screen.fill("#88E5FF")

    # Input
    keys = pygame.key.get_pressed()

    if keys[pygame.K_e]:
        zp.ThingSetVelocityY(bird, -12)

    zp.HandlePhysics([bird], 5)

    # Locking Camera to Bird kinda
    if zp.CameraGetPos(myCamera)[1] > zp.ThingGetPos(bird)[1]:
        zp.CameraSubPos(myCamera, [0, 0.25, 0])
    else:
        zp.CameraSetPosY(zp.ThingGetPosY(bird))
    zp.CameraSetPosX(myCamera, zp.ThingGetPosX(bird))

    # Tilting Bird
    zp.ThingSetRot(bird, [0, 0, min(zp.ThingGetVelocityY(bird) * 2, 40)])

    # Moving Pipe Pairs
    zp.ThingSubPos(pipe, [0.2, 0, 0])
    if myList[2].pos.x <= -8:
        SpawnPipePair(rand.random() * 3 + 1)

    zp.CameraSetTargetVector(myCamera, [0, 0, 1])

    zp.SetInternalCamera(myCamera)
    
    # Draw the screen
    for tri in zp.Raster():

        normal = zp.TriGetNormal(tri)
        zp.PgDrawTriS(tri, max((-normal[2] + -normal[1]) / 2, 0), screen, pygame)

    # Update display
    pygame.display.flip()
```
This GIF was made before I added colouring meshes.
<br>
![bird](https://user-images.githubusercontent.com/115175938/235061670-09c9c458-cecc-457f-8ff2-cdd33f3a8b11.gif)