<br>

**Everything is a list or tuple for the sake of speed, so most of the time there are two ways to retrieve variables: object functions, or accessing the lists directly. For all object functions, see the functions page**

<br>

## z3dpy.Vector(x, y, z)
Standard 3 point vector, could also be used as RGB
<br>

[0] - [2] are the x y and z
```python
# Vector(x, y, z)
myVector = [22.0, 34.0, 58.0]
# is the same as myVector = z3dpy.Vector(22, 34, 58)

print(myVector[1])
# result: 34
```
<br>

## z3dpy.Vector2(u, v)
2D Vector for future texture implementation
<br>

[0] is u, [1] is v
```python
myVector2 = [54.0, 32.0]

print(myVector[1])
# result: 32
```

<br>

## z3dpy.Vector4(x, y, z, w)
Vector with a W component for matrix math.
<br>

[0] - [2] are the x y and z, [3] is the w

```python
# Vector4(x, y, z, w)
myVector4 = [0.0, 1.0, 2.0, 3.0]

print(myVector4[2] + myVector4[3])
# result 5
```
<br>

## z3dpy.VectorUV(x, y, z)
A vector containing UV information and normal
<br>

[0] - [2] are the x, y, and z
<br>
[3] is the normal
<br>
[4] is the UV

```python
# VectorUV(x, y, z)
myVectorUV = z3dpy.VectorUV(0.0, 2.0, 1.0)

myVectorUV[4] = z3dpy.Vector2(15.0, 30.0)
```

<br>

## z3dpy.Tri(point1, point2, point3)
A triangle is made up of 3 vectors
<br>

[0] - [2] are the 3 points
<br>
[3] is the normal
<br>
[4] is world position
<br>
[5] is baked shade
<br>
[6] is colour
<br>
[7] is id

```python
# Tri(v1, v2, v3)
myTriangle = z3dpy.Tri([0.0, 0.0, 1.0], [0.0, 2.0, 0.0], [3.0, 0.0, 0.0])

print(myTriangle[0][2])
# result: 1
```
<br>

## z3dpy.Mesh(triangles, x, y, z)
A mesh is composed of a list of triangles, and has it's own x, y, and z

<br>

[0] is the list of triangles
<br>
[1] is the position
<br>
[2] is the rotation
<br>
[3] is the colour
<br>
[4] is the id
<br>
[5] is always -1 to indicate it's not an animMesh
<br>
[6] is the user variable

```python
# Mesh(triangleList, x, y, z)
# I'm not going to write it manually, just use the LoadMesh() function
# LoadMesh(filename)
myMesh = z3dpy.LoadMesh("engine/mesh/plane.obj")

myMesh[2][0] += 5
myMesh[3] = [255, 0, 0]
```
<br>

## z3dpy.Frame(tris, iNext, function)
A Frame is a simplified mesh for animMeshes.

<br>

[0] is the list of tris
<br>
[1] is the frame to jump to (-1 means no change)
<br>
[2] is the function that is performed on that frame

## z3dpy.AnimMesh(frames, x, y, z)
an AnimMesh is the same as a mesh except instead of a list of tris, it's a list of frames.

<br>

[0] is the list of frames
<br>
[1] is the position
<br>
[2] is rotation
<br>
[3] is colour
<br>
[4] is id
<br>
[5] is frame number
<br>
[6] is the user variable

```python
myAnimMesh = z3dpy.LoadAnimMesh("directory-to-obj.obj")

# Setting location
myAnimMesh[1] = [25, 30, 35]

# Setting colour
myAnimMesh[3] = (255, 0, 0)

# Printing the frame that is jumped to after frame 4, or -1
print(myAnimMesh[0][3][1])
```
<br>

## z3dpy.Thing(meshes, x, y, z)
A Thing is what you would typically refer to as an object, it can have multiple meshes and supports collisions.

Since meshes have their own pos and rot, think of it like a global and relative transform.

<br>

```python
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

<br>

## z3dpy.Dupe(iIndex, vPos, vRot)
A Dupe is a copy of a Thing, has it's own position and rotation but for everything else it points at the index of the OG

<br>

[0] is the index of the original Thing
<br>
[1] is position
<br>
[2] is rotation
<br>
[3]-[5] are unused, they're user vars now
<br>
[6] is -1 to indicate it's a dupe

```python
z3dpy.AddThing(thatTree)

z3dpy.AddDupe(thatTree, [3, 5, 0], [0, 45, 0])
z3dpy.AddDupe(thatTree, [6, 2, 1], [0, 20, 0])
z3dpy.AddDupe(thatTree, [8, 1, 2], [0, 60, 0])
```

<br>

## z3dpy.Hitbox(type, id, radius, height)
Hitbox object given to Things for collision.
<br>
All of the arguments are optional, by default creates a 1x1x1 cube
<br>

[0] is the type
<br>
[1] is the id
<br>
[2] is the radius
<br>
[3] is the height
<br>
[4] is the hitbox mesh for drawing

```python
myCharacter[4] = z3dpy.Hitbox(2, 0, 1.0, 1.0)

print(myCharacter[4][0])
# result: 2
```

<br>

## z3dpy.PhysicsBody()
Physics body given to Things for simulating physics.

<br>

[0] is the velocity
<br>
[1] is the acceleration
<br>
[2] is the mass
<br>
[3] is the friction
<br>
[4] is the bounciness

```python
z3dpy.SetupPhysics(myCharacter)

while True:
    # HandlePhysics(thingList, floorHeight)
    z3dpy.HandlePhysics([myCharacter], 2)
```

<br>

## z3dpy.Cam(x, y, z, width, height)
Camera object, for rendering.

<br>

```python
# [0] is position
myCamera[0] = [0.0, 0.0, 0.0]
z3dpy.CamGetPos(myCamera)
z3dpy.CamSetPos(myCamera, [0.0, 0.0, 0.0])


# [1] is rotation
myCamera[1] = [0.0, 0.0, 0.0]
z3dpy.CamGetRot(myCamera)
z3dpy.CamSetRot(myCamera, [0.0, 0.0, 0.0])


# [2] is screen height
myCamera[2] = 720
z3dpy.CamGetScH(myCamera)
z3dpy.CamSetScH(myCamera, 1080)


# [3] is screen width
myCamera[3] = 1280
z3dpy.CamGetScW(myCamera)
z3dpy.CamSetScW(myCamera, 1920)


# [4] is near clip
myCamera[4] = 0.1
z3dpy.CamGetNCl(myCamera)
z3dpy.CamSetNCl(myCamera, 0.5)


# [5] is far clip
myCamera[5] = 1500
z3dpy.CamGetFCl(myCamera)
z3dpy.CamSetFCl(myCamera, 1200)


# [6] is target location
myCamera[6] = [0.0, 2.0, 5.0]
z3dpy.CamGetTargetLoc(myCamera)
z3dpy.CamSetTargetLoc(myCamera, [0.0, 2.0, 6.0])

z3dpy.CamGetTargetDir(myCamera)
z3dpy.CamSetTargetDir(myCamera, [0.0, 0.0, 1.0])


# [7] is up vector (for some reason, up is +Y in terms of up vectors)
myCamera[7] = [0.0, 1.0, 0.0]
z3dpy.CamGetUpVector(myCamera)
z3dpy.CamSetUpVector(myCamera, [1.0, 0.0, 0.0])


# [8] is the user variable (due to the loose nature of python, it can be anything.)
myCamera[8] = True
z3dpy.CamGetUserVar(myCamera)
z3dpy.CamSetUserVar(myCamera, [0.0, 0.0, 0.0])
```

<br>

## z3dpy.Emitter(vPosition, mshTemplate, iMax, vVelocity, fLifetime, bActive)
Emitter object, for spawning particles.

<br>

[0] is the tuple of currently active particles
<br>
[1] is position
<br>
[2] is the template mesh
<br>
[3] is the velocity
<br>
[4] is the max # of particles
<br>
[5] is the lifetime
<br>
[6] is wether or not it's active
<br>

```python
myEmitter = z3dpy.Emitter([0, 0, 0], myMesh, 150, [0, -5, 2], 15.0, True)

myEmitter[1] = z3dpy.ThingGetPos(thatTree)

print(myEmitter[6])
```

<br>

## z3dpy.Part(vPosition, vVelocity, fTime)
Particle object, spawned through emitters with TickEmitters().

<br>

[0] is the time left
<br>
[1] is position
<br>
[2] is velocity
<br>

```python
myParticle = z3dpy.Part([0, 0, 0], [0, -5, 0], 5.0)

myParticle[1] = z3dpy.VectorAdd(myParticle[1], myParticle[2])

print(myParticle[0])
```

<br>

## Hit
Hits don't have a function, they are returned by RayIntersect functions

[0] is whether or not it hit
<br>
[1] is location of hit
<br>
[2] is normalized distance along line
<br>
[3] is normal of the hit triangle
<br>

```python

myHit = z3dpy.RayIntersectThingComplex(myRay, myThing)

if myHit[0]:
    print(myHit[1])
    print(myHit[2] * z3dpy.RayGetLength(myRay))

```