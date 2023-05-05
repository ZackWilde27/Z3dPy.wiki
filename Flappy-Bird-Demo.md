I wrote a flappy bird game as a test of the engine, so I'll go through the code here. All the OBJs for this can be downloaded from the repo's example folder


First we need to import z3dpy, pygame, and random. then initialize some stuff

```python
import z3dpy as z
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

"Things" in Z3dPy are objects in the game world, they can hold multiple meshes, support collisions (kinda), and have a global location and rotation.

To make it easier to read, I'll be putting each mesh in a variable before creating the Thing object.

Things are especially useful for the bird, because we can use two different meshes and assign them different colours

```python
myList = []

# Use the LoadMesh function to load an OBJ file
birdBody = z.LoadMesh("bird.obj", 0, 0, 0)
birdBeak = z.LoadMesh("beak.obj", 0, 0, 0)

z.MeshSetColour(birdBody, 255, 214, 91)
z.MeshSetColour(birdBeak, 255, 10, 18)

# We can group two meshes with different colours into one Thing
bird = z.Thing([birdBody, birdBeak], 0, 0, 5)
myList.append(bird)

planeMesh = z3dpy.LoadMesh("plane.obj", 0, 0, 0)

plane = z.Thing([planeMesh], 0, 5, 0)
myList.append(plane)

# These last two are going to be replaced by the pipe pair
myList.append(z.Thing([planeMesh], 0, 5, 0))
myList.append(z.Thing([planeMesh], 0, 5, 0))

pipeMesh = z.LoadMesh("pipe.obj", 0, 0, 0)
otherPipeMesh = z.LoadMesh("pipe.obj", 0, 0, 0)
z.MeshSetRot(otherPipeMesh, [0, 0, 180])
# Setting the colour to green
z.MeshSetColour(pipeMesh, 0, 255, 0)
z.MeshSetColour(pipMesh, 0, 255, 0)

# Pipe Pair
def SpawnPipePair(z):
    myList.pop()
    myList.append(z.Thing([pipeMesh, otherPipeMesh], 10, z, 5))

SpawnPipePair(-1)
```

Now, because our game is third person we could set our camera to look at our character, but I've found that simply moving the camera with the bird is good enough, so I'm not going to change the target.

```python
# Create our camera (x, y, z, width, height)
myCamera = z.Camera(0, 0, 3, 1280, 720)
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
    
    for tri in z.RasterThings(myList, myCamera):
        # DrawTriangleS() will use the lighting angle given to "shade" the triangle with it's colour.
        normal = z.TriangleGetNormal(tri)
        z.DrawTriangleS(tri, screen, max((normal[2] + normal[1]) / 2, 0), pygame)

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
if z.CameraGetPos(myCamera)[1] > z.ThingGetPos(bird)[1]:
    z.CameraSubPos(myCamera, [0, 0.25, 0])
else:
    z.CameraSetPosY(z.ThingGetPosY(bird))
z.CameraSetPosX(myCamera, z.ThingGetPosX(bird))

# Gravity
if birdVelocity < 1:
    birdVelocity += 0.04

# Tilting Bird
z.ThingSetRot(bird, [0, 0, min(max(birdVelocity, -1), 1)])

# Moving Pipe Pairs
z.ThingSubPos(myList[2], [0.2, 0, 0])
z.ThingSubPos(myList[3], [0.2, 0, 0])
if myList[2].pos.x <= -8:
    SpawnPipePair(rand.random() * 3 + 1)
    
# Moving the bird by it's velocity, if we're not on the ground
if z.ThingGetPos(bird)[1] < z.ThingGetPos(plane)[1] - 1 or birdVelocity < 0:
    z.ThingAddPos(bird, [0, birdVelocity, 0])
else:
    z.ThingSetPosY(bird, z.ThingGetPosY(plane) - 1)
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
    if z.CameraGetPos(myCamera)[1] > z.ThingGetPos(bird)[1]:
        z.CameraSubPos(myCamera, [0, 0.25, 0])
    else:
        z.CameraSetPosY(z.ThingGetPosY(bird))
    z.CameraSetPosX(myCamera, z.ThingGetPosX(bird))

    # Gravity
    if birdVelocity < 1:
        birdVelocity += 0.04

    # Tilting Bird
    z.ThingSetRot(bird, [0, 0, min(max(birdVelocity, -1), 1)])

    # Moving Pipe Pairs
    z.ThingSubPos(myList[2], [0.2, 0, 0])
    z.ThingSubPos(myList[3], [0.2, 0, 0])
    if myList[2].pos.x <= -8:
        SpawnPipePair(rand.random() * 3 + 1)
    
    # Moving the bird by it's velocity, if we're not on the ground
    if z.ThingGetPos(bird)[1] < z.ThingGetPos(plane)[1] - 1 or birdVelocity < 0:
        z.ThingAddPos(bird, [0, birdVelocity, 0])
    else:
        z.ThingSetPosY(bird, z.ThingGetPosY(plane) - 1)


        for tri in z3dpy.RasterThings(myList, myCamera):

            z3dpy.DrawTriangleS(tri, screen, max((tri.normal.z + tri.normal.y) / 2, 0), pygame)

        # Update display
        pygame.display.flip()
```

![bird](https://user-images.githubusercontent.com/115175938/235061670-09c9c458-cecc-457f-8ff2-cdd33f3a8b11.gif)