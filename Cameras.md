# z3dpy.Cam(x, y, z)

```python
myCamera = z3dpy.Cam(0.0, 0.0, 0.0)
```

Camera rotation is determined by it's target and up vector. The rot parameter has no effect, unless you are using SetTargetFP().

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

I'd recommend something like this:

```python
while True:
    # Update Cam Position
    z3dpy.CamSetPos(myCamera, [1.0, 2.0, 3.0])

    # Update Cam Target
    z3dpy.CamSetTarget(myCamera, z3dpy.ThingGetPos(myCharacter))

    # SetInternalCam
    z3dpy.SetInternalCam(myCamera)

    # Raster
    for tri in z3dpy.Raster():
        #...
```

<br>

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

<br>

## Other

By default, the near clip is 0.1, and the far clip is 1500, but these can all be changed:
```python
# Function Version:

z3dpy.CamSetNCl(myCamera, 0.5)
z3dpy.CamSetFCl(myCamera, 1200)

print(z3dpy.CamGetNCl(myCamera))

```

For backwards compatibility, screenHeight and screenWidth are optional parameters in Cam(), which will set the global screenSize before returning the camera

```python
myCam = z3dpy.Cam(0, 0, 0, 1280, 720)

# It's equivalent to:
myCam = z3dpy.Cam(0, 0, 0)
z3dpy.screenSize = (1280, 720)
```

