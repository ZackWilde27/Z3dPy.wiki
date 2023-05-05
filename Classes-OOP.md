# OOP Objects

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Classes">Docs for function version can be found here</a>

## z3dpy.Vector(x, y, z)
Standard 3 point vector, could also be used as RGB
<br>

### Components: x, y, z
```python
# Vector(x, y, z)
myVector = z3dpy.Vector(22, 34, 58)

print(myVector.y)
# result: 34
```
<br>

## z3dpy.Vector4(x, y, z, w)
Vector with a W component for matrix math.
<br>

### Components: x, y, z, w

```python
# Vector4(x, y, z, w)
myVector4 = z3dpy.Vector4(0, 1, 2, 3)

print(myVector4.z + myVector4.w)
# result 5
```
<br>

## z3dpy.Triangle(point1, point2, point3)
A triangle is made up of 3 vectors
<br>

### Components: p1, p2, p3, normal, lighting, colour, wpos, id

```python
# Triangle(v1, v2, v3)
myTriangle = z3dpy.Triangle(myVector, myOtherVector, myThirdVector)

print(myTriangle.normal.x)
```
<br>

## z3dpy.Mesh(triangles, x, y, z)
A mesh is composed of a list of triangles, and has it's own x, y, and z

<br>

### Components: tris, pos, rot, colour, id

```python
# Mesh(triangleList, x, y, z)
# Ain't nobody got time to write it manually, just use the LoadMesh() function
# LoadMesh(filename, x, y, z)
myMesh = z3dpy.LoadMesh("engine/mesh/plane.obj", 0, 0, 0)
myMesh.rot.x += 5
myMesh.colour = z3dpy.Vector(255, 0, 0)
```
<br>

## z3dpy.Thing(meshes, x, y, z)
A Thing is what you would typically refer to as an object, it can have multiple meshes and supports collisions.
For a single mesh, simply put it in a list with [myMesh]

Since meshes have their own pos and rot, think of it like a global and relative transform.

<br>

### Components: meshes, pos, rot, id, hitbox, bbR, bbH, collisionId, collisionType, SetCollisionParams()

bbR is hitbox radius, bbH is hitbox height.
<br>
Only things with the same collisionId will check for collisions
<br>
For collisionType: 0 = sphere, 1 = cylinder, 2 = cube.
<br>
hitbox is part of a wip debug mode that draws the hitboxes to the screen, so it's not used

```python
# Thing(meshList, x, y, z)
myThing = z3dpy.Thing([myMesh, myOtherMesh], 3, 8, 7)
myThing.rot.y = 90
print(myThing.pos.x)
# result: 3
```

<br>

## z3dpy.Camera(x, y, z, width, height, screenWidth, screenHeight, fov, nearClip, farClip)
Camera object for rendering triangles.

<br>

### Components: x, y, z, roll, pitch, yaw, fov, scrH, scrW, scrHh, scrWh, nc, fc, target, forward, up, theta, tan, a


```python
switch = True
# Camera(x, y, z, screenWidth, screenHeight)
myCamera = z3dpy.Camera(0, 0, 0, 1280, 720)
myOtherCamera = z3dpy.Camera(15, 5, 0, 1280, 720)

myCamera.target = myOtherCamera.pos
myOtherCamera.target = myCamera.pos

if switch:
    cameraToUse = myCamera
else:
    cameraToUse = myOtherCamera
```