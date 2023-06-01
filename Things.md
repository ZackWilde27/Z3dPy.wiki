# z3dpy.Thing(meshList, x, y, z)

Things are objects in the game world, have a list of meshes and can be given a hitbox/physics body.

Meshes have their own position and rotation, so think of it like a global and local transform.

Translation happens after rotation, so positional offsets are in world space, not considering rotation.

```python
# z3dpy.LoadMesh(filename)
myMesh = z3dpy.LoadMesh("z3dpy/mesh/susanne.obj")
# optionally you can specify location and scale:
# z3dpy.LoadMesh(filename, x, y, z, sclX, sclY, sclZ)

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
```
Details can be found on the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Collisions">collisions</a> page

Things can also be given a physics body for simulating physics:

```python
z3dpy.ThingSetupPhysics(myThing)
```
Details can be found on the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Z3dPy-Physics">physics</a> page
 