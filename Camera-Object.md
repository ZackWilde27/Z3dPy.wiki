# z3dpy.Cam(x, y, z, screenWidth, screenHeight)

```python
myCamera = z3dpy.Cam(0.0, 0.0, 0.0, 1280, 720)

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

Camera rotation is determined by it's target and up vector. The rot parameter has no effect, unless you are using SetTargetFP().

By default, the up vector is up along the y axis, and the target is forward along the Z axis.

<br>

## Targets

If you want a first person camera, use CamSetTargetFP(camera) or CamSetTargetDir(camera, vector)

If you want a third person camera, use CamSetTargetLoc(camera, vector)

Up vector normally remains the same, but it can also be changed

```python
# Third person camera

z3dpy.CamSetTargetLoc(myCamera, z3dpy.ThingGetPos(myCharacter))

# First person camera

# SetTargetVector() takes a normalized vector, meaning it goes from -1 to 1 to indicate direction.
z3dpy.CamSetTargetDir(myCamera, [0, 0, 1])

# For an easier first person camera, I've also added SetTargetFP()
# Uses camera's rotation values to determine target
z3dpy.CamSetTargetFP(myCamera)
```

You'll need to update the target per frame if the camera's going to move, or it'll continue looking at the same spot.

## FOV / Aspect Ratio

Because of the switch to how-projection, FOV and aspect ratio are handled by constants. To change either of these, calculate new constants:

```python
# FOV is 90 by default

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

By default, the near clip is 0.1, and the far clip is 1500, but these can all be changed:
```python
# Function Version:

z3dpy.CamSetNCl(myCamera, 0.5)
z3dpy.CamSetFCl(myCamera, 1200)

print(z3dpy.CamGetNCl(myCamera))

```

<br>

