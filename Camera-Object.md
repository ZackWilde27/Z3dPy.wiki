# z3dpy.Camera(x, y, z, screenWidth, screenHeight)

```python
myCamera = z3dpy.Camera(0, 0, 0, 1280, 720)
```

Camera rotation is determined by it's Target and Up Vector.

<br>

By default, the Up Vector is up along the y axis, and the target is forward along the Z axis.

If you want a first person camera, use CameraSetTargetFP(camera) or CameraSetTargetVector(camera, vector)

If you want a third person camera, use CameraSetTargetLocation(camera, vector)

Up vector normally remains the same, but if your game needs it: CameraSetUpVector(camera, vector)

```python
# Third person camera

# Function Version:
z3dpy.CameraSetTargetLocation(myCamera, z3dpy.ThingGetPos(myCharacter))

# OOP Version:
myCamera.SetTargetLocation(myCharacter.pos)


# First person camera

# Function Version:
# SetTargetFP() will use the camera's rot value to determine the target.
z3dpy.CameraSetTargetFP(myCamera)


# OOP Version:
myCamera.SetTargetVector(z3dpy.Vector(0, 0, 1))
```

By default, FOV is 90, the near clip is 0.1, and the farClip is 1500, but these can all be changed:
```python
# Function Version:

z3dpy.CameraSetNCl(myCamera, 0.5)
z3dpy.CameraSetFCl(myCamera, 1200)

# To change FOV, new constants need to be calculated.
z3dpy.FindHowVars(75)

print(z3dpy.CameraGetNCl(myCamera))


# OOP Version:

myCamera.fov = 75
myCamera.nc = 0.5
myCamera.fc = 1200

print(myCamera.fov)

print(myCamera.nc)

```

<br>

