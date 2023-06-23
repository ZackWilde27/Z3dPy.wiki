Say we have myCharacter and thatTree as things, and a basic draw loop:

```python
myCharacter = z3dpy.Thing([charBody, charSword], 0, 0, 0)
thatTree = z3dpy.Thing([treeMesh], 2, 5, 6)

z3dpy.AddThing(myCharacter)
z3dpy.AddThing(thatTree)

while True:
    for tri in z3dpy.Raster()
        z3dpy.PgDrawTriF(tri, -z3dpy.TriGetNormal(tri)[2], screen, pygame)

    pygame.display.flip()
```

In order to simulate collisions, each thing needs a hitbox.

```python
# Setup Hitbox
z3dpy.ThingSetupHitbox(myCharacter)
z3dpy.ThingSetupHitbox(thatTree)
```

To change the parameters of the hitbox, use ThingSetCollision()

```python
# ThingSetCollision(thing, type, id, radius, height)
z3dpy.ThingSetCollision(myCharacter, 2, 0, 1, 1)
```

Type determines the shape, 0 = sphere, 1 = cylinder and 2 = cube.

*Cube is tested stable, the others not so much*

Only hitboxes with the same Id will collide.

Radius determines the width/length of the cube, or radius of the sphere/cylinder

Height determines the height of the cube or cylinder

<br>

## BasicHandleCollisions()

BasicHandleCollisions() requires two things that are colliding, so first GatherCollisions()

```python
# GatherCollisions(thingList)
# returns a list of lists, containing the two items that are colliding
# no repeats
for collision in z3dpy.GatherCollisions([myCharacter, thatTree]):
    firstThing = collision[0]
    secondThing = collision[1]
    # custom collision routine, or just
    z3dpy.BasicHandleCollisions(collision)
```
GatherCollisions() will return a reference to the things, so everything will propagate back to the original thing

<br>

## PhysicsCollisions(things)

PhysicsCollisions() does the gathering, and decides how to handle collisions.

It requires one or more things to have physics bodies. For this demonstration, myCharacter is the physics body and everything else is static.

```python

z3dpy.ThingSetupHitbox(myCharacter)

z3dpy.ThingSetupPhysics(myCharacter)

while True:

    z3dpy.HandlePhysics([myCharacter], 2)

    for tri in z3dpy.Raster()
        z3dpy.PgDrawTriF(tri, -z3dpy.TriGetNormal(tri)[2], screen, pygame)

    pygame.display.flip()
```

Now that we're using the physics engine, add the PhysicsCollisions() function to our loop.

Make sure it comes after HandlePhysics() so things are never drawn colliding.

```python
while True:

    z3dpy.HandlePhysics([myCharacter], 2)

    z3dpy.PhysicsCollisions([myCharacter, thatTree])

    for tri in z3dpy.Raster()
        z3dpy.PgDrawTriF(tri, -z3dpy.TriGetNormal(tri)[2], screen, pygame)
```

PhysicsCollisions() will GatherCollisions(), then applies velocity to push them apart. 

<br>

Will only push things that have a PhysicsBody. When a non-physics thing is encountered, it'll use BasicHandleCollisions().