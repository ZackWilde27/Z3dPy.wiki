# z3dpy.Camera(x, y, z, screenWidth, screenHeight, fov, nearClip, farClip)

For the most flexibility, the camera direction is determined by it's Target and Up Vector.



<br>

By default, the Up Vector is up along the y axis, and the target is forward along the Z axis. This is suited for first person games, but if you wanted a third person game, simply define the target as a location rather than normalized direction, and the camera will point at it.

<br>

Up Vector usually remains unchanged. Unless you're doing weird gravity stuff, Up is always the same.