The Z3dPy Physics Engine is quite basic but good enough for most applications.

Say we have a Thing object for our character, and a basic draw loop:
```python
myCharacter = z3dpy.Thing([charBody, charSword], 0, 0, 0)

while True:
    for tri in Raster():
        z3dpy.PgDrawTriF(tri, -zp.TriGetNormal(tri)[2], screen, pygame)

    pygame.display.flip()
```

To enable physics, we need to add a physics body to our character, then add the HandlePhysics() function to our loop.

```python
myCharacter = z3dpy.Thing([charBody, charSword], 0, 0, 0)

z3dpy.ThingSetupPhysics(myCharacter)

while True:

    # HandlePhysics(thingList, floorHeight)
    z3dpy.HandlePhysics([myCharacter], 2)

    for tri in RasterThings([myCharacter], myCamera):
        z3dpy.PgDrawTriF(tri, -zp.TriGetNormal(tri)[2], screen, pygame)

    pygame.display.flip()
```

The HandlePhysics() function needs a list of things to handle, and a floor height, which things will not fall past. (Gravity is built in)

Now we can add a jump button for our character.

```python
while True:

    keys = pygame.key.get_pressed()

    if keys[pygame.K_e]:
        zp.ThingSetVelocityY(myCharacter, -12)

    # HandlePhysics(thingList, floorHeight)
    z3dpy.HandlePhysics([myCharacter], 2)
```

Physics Bodies have 4 variables you can change:

- Velocity: How much the position changes each frame

- Acceleration: How much the velocity changes each frame

- Mass: How much force an object exerts when colliding. (0+)

- Friction: When colliding with another thing, how much is their velocity dampened. (0-1)

- Bounciness: When hitting the ground or an object without physics, how much is the dominant direction reflected (0-1)

<br>

Air Drag is how much velocity falls off each frame, and is a global variable
```python
z3dpy.airDrag = 0.02
```

<br>

If you want to change the gravity direction or strength, it can be accessed with the z3dpy.gravityDir variable
```python
z3dpy.gravityDir = [0, 9.8, 0]
```

<br>

The physics collision system is on the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Collisions">collisions</a> page

<br>



Physics Functions:
<br>
 - ThingSetVelocity()

<br>

 - ThingSetVelocityX()
 - ThingSetVelocityY()
 - ThingSetVelocityZ()

<br>

 - ThingGetVelocity()

<br>

 - ThingGetVelocityX()
 - ThingGetVelocityY()
 - ThingGetVelocityZ()

<br>

 - ThingAddVelocity()
 - ThingSubVelocity()

<br>

 - ThingSetAcceleration()
 - ThingGetAcceleration()

<br>

 - ThingSetMass()
 - ThingGetMass()

<br>

 - ThingSetFriction()
 - ThingGetFriction()

<br>

 - ThingSetBounciness()
 - ThingGetBounciness()