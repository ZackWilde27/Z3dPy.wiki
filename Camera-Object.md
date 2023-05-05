# z3dpy.Camera(x, y, z, screenWidth, screenHeight)

```python
myCamera = z3dpy.Camera(0, 0, 0, 1280, 720)
```

For the most flexibility, the camera direction is determined by it's Target and Up Vector.

<br>

By default, the Up Vector is up along the y axis, and the target is forward along the Z axis. This is suited for first person games, but if you wanted a third person game, simply define the target as a location rather than a direction, and the camera will point at it. A direction is simply a vector where the x, y, and z are between 0 and 1

```python
# Third person camera
z3dpy.CameraSetTarget(myCamera, z3dpy.ThingGetPos(myCharacter))

# First person camera
#z3dpy.CameraSetTarget(myCamera, z3dpy.VectorAdd(z3dpy.CameraGetPos(myCamera), [0, 0, 1]))
```

By default, FOV is 90, the near clip is 0.1, and the farClip is 1500, but these can all be changed with these functions:
```python
z3dpy.CameraSetFOV(myCamera, 75)

z3dpy.CameraSetNCl(myCamera, 0.5)
z3dpy.CameraSetFCl(myCamera, 1200)

# They can also be retrieved with similarly named functions:

z3dpy.CameraGetFOV(myCamera)

z3dpy.CameraGetNCl(myCamera)

```

<br>

Up Vector usually remains unchanged. Unless you're doing weird gravity stuff, Up is always the same.