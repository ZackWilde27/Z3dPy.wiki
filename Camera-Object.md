# z3dpy.Camera(x, y, z, screenWidth, screenHeight)

```python
myCamera = z3dpy.Camera(0, 0, 0, 1280, 720)
```

Camera rotation is determined by it's Target and Up Vector. The rot parameter has no effect, unless you are using SetTargetFP().

By default, the Up Vector is up along the y axis, and the target is forward along the Z axis.

<br>

## Targets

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
z3dpy.CameraSetTargetVector(myCamera, [0, 0, 1])


# OOP Version:
myCamera.SetTargetVector(z3dpy.Vector(0, 0, 1))



# Function version also has SetTargetFP(), which uses the camera rotation to get the target.
z3dpy.CameraSetTargetFP(myCamera)
```

If your target is a static vector, the camera will continue looking at the same spot when the camera moves.

You'll need to update the camera target when the camera moves, or per frame.

## FOV / Aspect Ratio
Function version only

Because of the switch to how-projection, FOV and Aspect Ratio are handled by constants. To change either of these, calculate new constants:

```python
# For an FOV of 75
z3dpy.FindHowVars(75)

# For an FOV of 60 and a of 21:9
z3dpy.FindHowVars(60, 9/21)

# For an FOV of 90 and a of 4:3
z3dpy.FindHowVars(90, 3/4)

# This may take some time depending on your machine,
# so take note of the results and skip it
z3dpy.SetHowVars(0.7330638661047614, 1.3032245935576736)
```

## Other

By default, the near clip is 0.1, and the farClip is 1500, but these can all be changed:
```python
# Function Version:

z3dpy.CameraSetNCl(myCamera, 0.5)
z3dpy.CameraSetFCl(myCamera, 1200)

print(z3dpy.CameraGetNCl(myCamera))


# OOP Version:

myCamera.fov = 75
myCamera.nc = 0.5
myCamera.fc = 1200

print(myCamera.fov)

print(myCamera.nc)

```

<br>

