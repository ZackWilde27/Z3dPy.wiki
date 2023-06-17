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

Up vector normally remains the same, but it can also be changed

```python
# Third person camera

z3dpy.CameraSetTargetLocation(myCamera, z3dpy.ThingGetPos(myCharacter))

# First person camera

# SetTargetVector() takes a normalized vector, meaning it goes from -1 to 1 to indicate direction.
z3dpy.CameraSetTargetVector(myCamera, [0, 0, 1])

# For an easier First person camera, I've also added SetTargetFP()
# Uses camera's rotation values to determine target
z3dpy.CameraSetTargetFP(myCamera)


# OOP Versions:
myCamera.SetTargetLocation(myCharacter.pos)

myCamera.SetTargetVector(z3dpy.Vector(0, 0, 1))
```

You'll need to update the target per frame if the camera's going to move, or it'll continue looking at the same spot.

## FOV / Aspect Ratio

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

