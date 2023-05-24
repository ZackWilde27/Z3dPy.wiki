The collision engine in Z3dPy is still a work-in-progress, but is functional.

## Basic Collisions

Say we have our character as a thing, and a basic draw loop:

```python
myCharacter = z3dpy.Thing([charBody, charSword], 0, 0, 0)

while True:
    for tri in z3dpy.RasterThings([myCharacter], myCamera)
        z3dpy.PgDrawTriangleF(tri, -z3dpy.TriangleGetNormal(tri)[2], screen, pygame)

    pygame.display.flip()
```

To enable collisions, we have to add a hitbox to our character. Since we aren't using the physics engine in this case, we loop through any collisions, and use BasicHandleCollisions()

```python
myCharacter = z3dpy.Thing([charBody, charSword], 0, 0, 0)

# Hitbox(type, id, radius, height)
z3dpy.ThingSetupHitbox(myCharacter)

while True:

    for collision in z3dpy.GatherCollisions([myCharacter, thatTree])
        z3dpy.BasicHandleCollisions(collision)

    for tri in z3dpy.RasterThings([myCharacter], myCamera)
        z3dpy.PgDrawTriangleF(tri, -z3dpy.TriangleGetNormal(tri)[2], screen, pygame)
```

Hitbox type determines the shape, 0 = sphere, 1 = cylinder and 2 = cube.

Cube is tested stable, the others not so much

Only hitboxes with the same Id will collide. I'd just put it at 0 by default.

Hitbox radius determines the width/length of the cube, or radius of the sphere/cylinder

Hitbox height determines the height of the cube or cylinder

<br>

## Physics Collisions

The physics engine has a much better collision handler, but it requires a bit of setup, see the physics engine page.

```python
myCharacter = z3dpy.Thing([charBody, charSword], 0, 0, 0)

z3dpy.ThingSetupHitbox(myCharacter)

z3dpy.ThingSetupPhysics(myCharacter)

while True:

    z3dpy.HandlePhysics([myCharacter], 2)

    for tri in z3dpy.RasterThings([myCharacter], myCamera)
        z3dpy.PgDrawTriangleF(tri, -zp.TriangleGetNormal(tri)[2], screen, pygame)

    pygame.display.flip()
```

Now that we're using the physics engine, add the PhysicsCollisions() function to our loop

```python
while True:

    z3dpy.HandlePhysics([myCharacter], 2)

    z3dpy.PhysicsCollisions([myCharacter, thatTree])

    for tri in z3dpy.RasterThings([myCharacter], myCamera)
        z3dpy.PgDrawTriangleF(tri, -zp.TriangleGetNormal(tri)[2], screen, pygame)
```

### BasicHandleCollisions
BasicHandleCollisions() will check which object is movable, and set it's position to be outside the radius.

### PhysicsCollisions
PhysicsCollisions() will GatherCollisions(), then applies velocity to push them apart. 
<br>
Will only push things that have a PhysicsBody, so you can put things that don't have physics in there