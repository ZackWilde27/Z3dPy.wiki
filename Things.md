# z3dpy.Thing(meshList, x, y, z)

Things are objects in the game world, have a list of meshes and can be given a hitbox/physics body.

Meshes have their own position and rotation, so think of it like a global and local transform.

Translation happens after rotation, so positional offsets are in world space, not relative.

```python
# z3dpy.LoadMesh(filename, x, y, z)
# optionally you can specify scale:
# z3dpy.LoadMesh(filename, x, y, z, sclX, sclY, sclZ)
myMesh = z3dpy.LoadMesh("z3dpy/mesh/susanne.obj", 0, 0, 0)

myThing = z3dpy.Thing([myMesh], 25, 1, 7)

z3dpy.ThingSetRot(myThing, [90, 0, 0])
print(z3dpy.ThingGetPos(myThing))
```

Things can be given a hitbox for gathering collisions:

```python
z3dpy.ThingSetupHitbox(myThing)

# Now we can customize the hitbox
# ThingSetCollision(thing, type, id, radius, height)
z3dpy.ThingSetCollision(myThing, 2, 0, 1, 1)

# Each frame we can check for collisions with GatherCollisions()
# GatherCollisions(thingList)
for collision in z3dpy.GatherCollisions([myThing, thatTree]):
    z3dpy.BasicHandleCollisions(collision)
```
Details can be found on the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Collisions">collisions</a> page

Things can also be given a physics body for simulating physics:

```python
z3dpy.ThingSetupPhysics(myThing)

while True:
    # HandlePhysics(thingList)
    z3dpy.HandlePhysics([myThing])
    # Gravity is built in, so you can optionally specify the floor height (default is 0 on the Y axis)
    z3dpy.HandlePhysics([myThing], 2)
```
Details can be found on the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Z3dPy-Physics">physics</a> page

Thing functions can be found on the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Functions">functions</a> page
 