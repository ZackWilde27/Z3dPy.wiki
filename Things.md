# z3dpy.Thing(meshList, x, y, z)

Things are objects in the game world, have a list of meshes and can be given a hitbox/physics body.

Meshes have their own position and rotation, so think of it like a global and local transform.

Translation happens after rotation, so local vs global offsets are in world space, not considering rotation.

```python

myThing = z3dpy.Thing([myMesh, myOtherMesh], 12.0, 45.0, 23.52)

# [0] is the list of meshes
myThing[0][0] = myOtherOtherMesh


# [1] is position
myThing[1] = [0.0, 0.0, 0.0]
z3dpy.ThingGetPos(myThing)
z3dpy.ThingSetPos(myThing, [0.0, 0.0, 0.0])


# [2] is rotation
myThing[2] = [0.0, 0.0, 0.0]
z3dpy.ThingGetRot(myThing)
z3dpy.ThingSetRot(myThing, [0.0, 0.0, 0.0])


# [3] is hitbox
myThing[3] = z3dpy.Hitbox()
z3dpy.ThingSetupHitbox(myThing)


# [4] is physics body
myThing[4] = z3dpy.PhysicsBody()
z3dpy.ThingSetupPhysics(myThing)


# [5] is wether or not it's movable
myThing[5] = False
z3dpy.ThingGetMovable(myThing)
z3dpy.ThingSetMovable(myThing, False)


# [6] is internal id (should not be changed as it stores the index for RemoveThing())
myThing[6] = 0
z3dpy.ThingGetId(myThing)
z3dpy.ThingSetId(myThing, 0)


# [7] is user variable (due to the loose nature of python, it can be anything)
myThing[7] = True
z3dpy.ThingGetUserVar(myThing)
z3dpy.ThingSetUserVar(myThing, [0.0, 0.0, 0.0])
```

## Creating Things

```python
# LoadMesh(filename)
myMesh = z3dpy.LoadMesh("z3dpy/mesh/susanne.obj")

# Thing(meshList, x, y, z)
myThing = z3dpy.Thing([myMesh], 25, 1, 7)

# ThingSetRot(thing, vector)
z3dpy.ThingSetRot(myThing, [90, 0, 0])

print(z3dpy.ThingGetPos(myThing))
```

Objects with multiple colours can be made by separating a mesh into pieces.

```python

sword_metal = z3dpy.LoadMesh("directory-to-obj.obj")
sword_wood = z3dpy.LoadMesh("directory-to-obj.obj")

z3dpy.MeshSetColour(sword_metal, [219, 219, 219])
z3dpy.MeshSetColour(sword_wood, [190, 128, 82])

sword = z3dpy.Thing([sword_metal, sword_wood], 0, 0, 0)

```

## Hitboxes

Things can be given a hitbox for gathering collisions:

```python
z3dpy.ThingSetupHitbox(myThing)


# ThingSetCollision(thing, type, id, radius, height)
z3dpy.ThingSetCollision(myThing, 2, 0, 1, 1)
# These are also optional parameters for ThingSetupHitbox()

# Type:
# 0 is sphere, 1 is cylinder, and 2 is cube
# I'd go with cube as it's the most stable

# Id:
# 2 things will only collide if their IDs match.

# Radius:
# Radius of the sphere/cylinder or length/width of cube

# Height:
# Height of cylinder or cube


# Collisions can be handled either manually or with the physics system.

# Manually:
for collision in z3dpy.GatherCollisions([myThing, myOtherThing]):
    thing1 = collision[0]
    thing2 = collision[1]
    # Your code here

```
Details can be found on the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Collisions">collisions</a> page

## Physics

Things can also be given a physics body for simulating physics:

```python
z3dpy.ThingSetupPhysics(myThing)

while True:
    # HandlePhysicsFloor(thingList, floorHeight)
    z3dpy.HandlePhysicsFloor([myThing], 0)
```

The physics system also does collisions.

```python
z3dpy.ThingSetupPhysics(myThing)

z3dpy.ThingSetupHitbox(myThing)

while True:
    # HandlePhysicsFloor(thingList, floorHeight)
    z3dpy.HandlePhysicsFloor([myThing], 0)

    # PhysicsCollisions(thingList)
    z3dpy.PhysicsCollisions([myThing, myOtherThing])
```

PhysicsCollisions() will GatherCollisions(), then applies an outward force to whichever ones have physics bodies

Details can be found on the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Z3dPy-Physics">physics</a> page
 