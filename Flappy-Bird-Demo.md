I wrote a flappy bird game as a test of the engine, so I'll go through the code here. The final script can be found in the examples folder.


First we need to import z3dpy, pygame, and random. then initialize some stuff

```python
import z3dpy as zp
import pygame
import random as rand

# PyGame Stuff
pygame.init()
screen = pygame.display.set_mode((1280, 720))
clock = pygame.time.Clock()
```

Now, because our game is third person we could set our camera to look at our character, but I've found that simply moving the camera with the bird is good enough, so I'm not going to change the target.

```python
# Create our camera (x, y, z, width, height)
myCamera = zp.Camera(0, 0, 3, 1280, 720)
```

Next we load our objects into the scene

We could create a list of meshes and use the RasterMeshList() function, but to get physics we'll need Things

"Things" in Z3dPy are objects in the game world, they can hold multiple meshes, support physics/collisions, and since each mesh can have a position and rotation, it's like a global vs relative transform.

To make it easier to read, I'll be putting each mesh in a variable before creating the Thing object.

```python
# Use the LoadMesh function to load an OBJ file
birdBody = zp.LoadMesh("mesh/bird.obj", 0, 0, 0)
birdBeak = zp.LoadMesh("mesh/beak.obj", 0, 0, 0)

# Set the colour of each part
zp.MeshSetColour(birdBody, [255, 214, 91])
zp.MeshSetColour(birdBeak, [255, 10, 18])

# Group them into one Thing
bird = zp.Thing([birdBody, birdBeak], 0, 0, 5)

```

To enable physics for our bird, we give it a physics body with bird[6] = z3dpy.PhysicsBody()

```python
# Group them into one Thing
bird = zp.Thing([birdBody, birdBeak], 0, 0, 5)

bird[6] = zp.PhysicsBody()

```

Now we define the rest of our objects

```python
# Ground

planeMesh = zp.LoadMesh("plane.obj", 0, 0, 0)

plane = zp.Thing([planeMesh], 0, 5, 0)

# Pipe

pipeMesh = zp.LoadMesh("pipe.obj", 0, 0, 0)
otherPipeMesh = zp.LoadMesh("pipe.obj", 0, 0, 0)
zp.MeshSetRot(otherPipeMesh, [0, 0, 180])

# Setting the colour to green
zp.MeshSetColour(pipeMesh, [0, 255, 0])
zp.MeshSetColour(pipMesh, [0, 255, 0])

pipe = zp.Thing([pipeMesh, otherPipeMesh], 10, 0, 5)

# Pipe Pair
def ResetPipePair(z):
    zp.ThingSetPos(pipe, [10, z, 5]))

ResetPipePair(-1)
```

Now for the draw loop, using the RasterThings() function, making sure to include HandlePhysics() for our bird

```python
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

    # HandlePhysics(thingList, floorHeight)
    zp.HandlePhysics([bird], 5)
    
    # Draw the screen
    for tri in zp.RasterThings([bird, plane, pipe], myCamera):
        # DrawTriangleS() will use the lighting angle given to "shade" the triangle with it's colour.
        normal = zp.TriangleGetNormal(tri)
        zp.PgDrawTriangleS(tri, screen, max((normal[2] + normal[1]) / 2, 0), pygame)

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
birdBody = zp.LoadMesh("mesh/bird.obj", 0, 0, 0)
birdBeak = zp.LoadMesh("mesh/beak.obj", 0, 0, 0)

# Set the colour of each part
zp.MeshSetColour(birdBody, [255, 214, 91])
zp.MeshSetColour(birdBeak, [255, 10, 18])

# Group them into one Thing
bird = zp.Thing([birdBody, birdBeak], 0, 0, 5)

bird[6] = zp.PhysicsBody()

# Ground

planeMesh = zp.LoadMesh("plane.obj", 0, 0, 0)

plane = zp.Thing([planeMesh], 0, 5, 0)

# Pipe

pipeMesh = zp.LoadMesh("pipe.obj", 0, 0, 0)
otherPipeMesh = zp.LoadMesh("pipe.obj", 0, 0, 0)
zp.MeshSetRot(otherPipeMesh, [0, 0, 180])

# Setting the colour to green
zp.MeshSetColour(pipeMesh, [0, 255, 0])
zp.MeshSetColour(pipMesh, [0, 255, 0])

pipe = zp.Thing([pipeMesh, otherPipeMesh], 10, 0, 5)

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
    
    # Draw the screen
    for tri in zp.RasterThings([bird, plane, pipe], myCamera):

        normal = zp.TriangleGetNormal(tri)
        zp.PgDrawTriangleS(tri, screen, max((-normal[2] + -normal[1]) / 2, 0), pygame)

    # Update display
    pygame.display.flip()
```
This GIF was made before I added colouring meshes.
<br>
![bird](https://user-images.githubusercontent.com/115175938/235061670-09c9c458-cecc-457f-8ff2-cdd33f3a8b11.gif)