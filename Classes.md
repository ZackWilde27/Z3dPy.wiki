## z3dpy.Vector(x, y, z)
Standard 3 point vector, could also be used as RGB
### Components: x, y, z
```python
myVector = z3dpy.Vector(0, 34, 0)
myVector.z = myVector.y / 2
```
<br>

## z3dpy.Vector4(x, y, z, w)
Vector with a W component for matrix math.
### Components: x, y, z, w

```python
myVector4 = z3dpy.Vector4(0, 1, 2, 3)
myVector4.w = myVector4.x + myVector4.y
```
<br>

## z3dpy.Triangle(point1, point2, point3)
A triangle is made up of 3 vectors
### Components: p1, p2, p3, lighting, normal

```python
myTriangle = z3dpy.Triangle(z3dpy.Vector(0, 0, 2), z3dpy.Vector(0, 2, 0), z3dpy.Vector(2, 0, 0))
print(myTriangle.normal.z)
```
<br>

## z3dpy.Mesh(triangles, x, y, z)
A mesh is composed of a list of triangles, and has it's own x, y, and z
### Components: tris, pos, rot, colour, id, SetColour(), SetId()
SetColour() takes a vector and sets the colour accordingly. DrawTriangleS() will shade using this colour.
<br>

SetId() will cause all projected triangles from this mesh to share the id, so you know when a triangle came from a specific mesh

<br>

```python
# For your sake and mine, I wouldn't write it out manually, just use the LoadMesh() function
# LoadMesh(filename, x, y, z)
myMesh = z3dpy.LoadMesh("engine/mesh/plane.obj", 0, 0, 0)
myMesh.rot.x += 5
myMesh.SetColour(255, 0, 0)
```

## z3dpy.Thing(meshes, x, y, z)
A Thing is what you would typically refer to as an object, it can have multiple meshes and supports collisions.
For a single mesh, simply put it in a list with [myMesh]
### Components: meshes, pos, rot, id, hitbox, SetCollisionParams()

SetCollisionParams() changes the shape and size of the hitbox.
<br>

Since meshes have their own pos and rot, think of it like a global and relative transform.

```python
myThing = z3dpy.Thing([z3dpy.LoadMesh("engine/mesh/cube.obj")], 0, 8, 0)
# SetCollisionParams(id, radius, cylHeight)
# id: 0 = sphere, 1 = cylinder, 2 = cube
myThing.SetCollisionParams(2, 1, 1)
```

<br>

## z3dpy.Camera(x, y, z, width, height, fov, nearClip, farClip)
Camera object for rendering triangles.
### Components: x, y, z, roll, pitch, yaw, target, forward, up, GetVector()

GetVector() returns the x y and z as a vector

<br>

roll, pitch, and yaw don't do anything yet, but for now, rotation is controlled by it's target and up vector. The target should either be set to a look direction + camera position, or just raw position to look at.

```python
switch = True

myCamera = z3dpy.Camera(0, 0, 0, 1280, 720, 90, 0.1, 1500)
myOtherCamera = z3dpy.Camera(15, 5, 0, 1280, 720, 90, 0.1, 1500)

myCamera.target = myOtherCamera.pos
myOtherCamera.target = myCamera.pos

if switch:
    cameraToUse = myCamera
else:
    cameraToUse = myOtherCamera
```