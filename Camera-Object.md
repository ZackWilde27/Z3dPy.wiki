# z3dpy.Camera(x, y, z, screenWidth, screenHeight)

```python
myCamera = z3dpy.Camera(0, 0, 0, 1280, 720)
```

For the most flexibility, the camera direction is determined by it's Target and Up Vector.

<br>

By default, the Up Vector is up along the y axis, and the target is forward along the Z axis.

If you want a first person camera, use CameraSetTargetFP() or CameraSetTargetVector()

If you want a third person camera, use CameraSetTargetLocation()

```python
# Third person camera

# Function Version:
z3dpy.CameraSetTargetLocation(myCamera, z3dpy.ThingGetPos(myCharacter))

# OOP Version:
myCamera.SetTargetLocation(myCharacter.pos)


# First person camera

# Function Version:
z3dpy.CameraSetTargetVector(myCamera, [0, 0, 1])
# Or...
# SetTargetFP() will use the camera's rotation to set the target accordingly.
z3dpy.CameraSetTargetFP(myCamera)

# OOP Version:
myCamera.SetTargetVector(z3dpy.Vector(0, 0, 1))
```

By default, FOV is 90, the near clip is 0.1, and the farClip is 1500, but these can all be changed:
```python
# Function Version:

z3dpy.CameraSetFOV(myCamera, 75)
z3dpy.CameraSetNCl(myCamera, 0.5)
z3dpy.CameraSetFCl(myCamera, 1200)

# They can also be retrieved with similarly named functions:

print(z3dpy.CameraGetFOV(myCamera))
print(z3dpy.CameraGetNCl(myCamera))


# OOP Version:

myCamera.fov = 75
myCamera.nc = 0.5
myCamera.fc = 1200

print(myCamera.fov)

print(myCamera.nc)

```

<br>

Up Vector usually remains unchanged. Unless you're doing weird gravity stuff, Up is always the same.