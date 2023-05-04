<br>

**Everything is a list for the sake of speed, so most of the time there are two ways to retrieve variables: Functions, and accessing the lists directly. To see the object functions, see the functions page**

<br>

## z3dpy.Vector(x, y, z)
Standard 3 point vector, could also be used as RGB
<br>

[0] - [2] are the x y and z
```python
# Vector(x, y, z)
myVector = [22, 34, 58]
# is the same as myVector = z3dpy.Vector(22, 34, 58)

print(myVector[1])
# result: 34
```
<br>

## z3dpy.Vector4(x, y, z, w)
Vector with a W component for matrix math.
<br>

[0] - [2] are the x y and z, [3] is the w

```python
# Vector4(x, y, z, w)
myVector4 = [0, 1, 2, 3]

print(myVector4[2] + myVector4[3])
# result 5
```
<br>

## z3dpy.Triangle(point1, point2, point3)
A triangle is made up of 3 vectors
<br>

[0] - [2] are the 3 points, [3] is the normal, [4] is a user variable, [5] is colour, [6] is world position, and [7] is Id

```python
# Triangle(v1, v2, v3)
myTriangle = z3dpy.Triangle([0, 0, 1], [0, 2, 0], [3, 0, 0])

print(myTriangle[0][2])
# result: 1
```
<br>

## z3dpy.Mesh(triangles, x, y, z)
A mesh is composed of a list of triangles, and has it's own x, y, and z

<br>

[0] is the list of triangles, [1] is the position, [2] is the rotation, [3] is the colour, and [4] is the id

```python
# Mesh(triangleList, x, y, z)
# For your sake and mine, I wouldn't write it out manually, just use the LoadMesh() function
# LoadMesh(filename, x, y, z)
myMesh = z3dpy.LoadMesh("engine/mesh/plane.obj", 0, 0, 0)

myMesh[2][0] += 5
myMesh[3] = [255, 0, 0]
```
<br>

## z3dpy.Thing(meshes, x, y, z)
A Thing is what you would typically refer to as an object, it can have multiple meshes and supports collisions.
For a single mesh, simply put it in a list with [myMesh]

Since meshes have their own pos and rot, think of it like a global and relative transform.

<br>

[0] is the list of meshes
<br>
[1] is position
<br>
[2] is rotation
<br>
[3] is object id
<br>
[4] is hitbox mesh
<br>
[5] is hitbox radius
<br>
[6] is hitbox height
<br>
[7] is collision id
<br>
[8] is collision type

```python
# Thing(meshList, x, y, z)
myThing = z3dpy.Thing([myMesh, myOtherMesh], 3, 8, 7)

myThing[2][2] = 90

print(myThing[1][1])
# result: 8
```

<br>

## z3dpy.Camera(x, y, z, width, height)
Camera object for rendering triangles.

<br>

[0] is position
<br>
[1] is rotation
<br>
[2] is fov
<br>
[3] is screenHeight
<br>
[4] is screenWidth
<br>
[5] is screenHeight / 2
<br>
[6] is screenWidth / 2
<br>
[7] is near clip
<br>
[8] is far clip
<br>
[9] is target vector
<br>
[10] is forward vector
<br>
[11] is up vector
<br>
[12] is fov / 2
<br>
[13] is a tangent calculation needed for rendering
<br>
[14] is aspect ratio

```python
switch = True

# Camera(x, y, z, screenWidth, screenHeight)
myCamera = z3dpy.Camera(0, 0, 0, 1280, 720)
myOtherCamera = z3dpy.Camera(15, 5, 0, 1280, 720)

myCamera[9] = myOtherCamera[0]
myOtherCamera[9] = myCamera[0]

if switch:
    cameraToUse = myCamera
else:
    cameraToUse = myOtherCamera
```