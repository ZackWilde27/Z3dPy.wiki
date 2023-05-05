# z3dpy.Camera(x, y, z, screenWidth, screenHeight)
### Components: x, y, z, roll, pitch, yaw, fov, scrH, scrW, scrHh, scrWh, nc, fc, target, up, theta, tan, a
### Functions: GetPos(), SetPos(x, y, z), SetPosV(vector)

```python
myCamera = z3dpy.Camera(0, 0, 0, 1280, 720)
```


For the most flexibility, the camera direction is determined by it's Target and Up Vector.

<br>

By default, the Up Vector is up along the y axis, and the target is forward along the Z axis.

If you want a first person camera, the target should be set to the look direction + camera position

If you want a third person camera, the target should be set to your character's location

```python
# Third Person Camera
myCamera.target = myCharacter.pos

# First Person Camera
# Set to forward along the Z axis
myCamera.target = z3dpy.VectorAdd(myCamera.GetPos(), z3dpy.Vector(0, 0, 1))
```

By default, FOV is 90, the near clip is 0.1, and the farClip is 1500, but these can all be changed.
```python
myCamera.fov = 70

myCamera.nc = 0.2
myCamera.fc = 1200

print(myCamera.x)

```

<br>

Up Vector usually remains unchanged. Unless you're doing weird gravity stuff, Up is always the same.