# z3dpy.Camera(x, y, z, screenWidth, screenHeight, fov, nearClip, farClip)

For the most flexibility, the camera direction is determined by it's Target and Up Vector.



<br>

By default, the Up Vector is up along the y axis, and the target is forward along the Z axis. This is suited for first person games, but if you wanted a third person game, simply define the target as a location rather than a direction, and the camera will point at it. A direction is simply a vector where the x, y, and z are between 0 and 1

```python
myCamera.target = myCharacter.pos

# Forward along the Z axis instead
#myCamera.target = z3dpy.Vector(0, 0, 1)
```

<br>

Up Vector usually remains unchanged. Unless you're doing weird gravity stuff, Up is always the same.