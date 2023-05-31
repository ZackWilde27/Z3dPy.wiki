# z3dpy.Ray(vStartPos, vEndPos)

Rays are used for debugging.

```python
start = z3dpy.CameraGetPos(myCamera)
end = z3dpy.ThingGetPos(myCharacter)

myRay = z3dpy.Ray(start, end)

print(z3dpy.RayGetDirection(myRay))

# Rays in the global list will be drawn with DebugRaster()
z3dpy.rays.append(myRay)

for tri in z3dpy.DebugRaster():
    # Debug triangles, like rays and lights will have an id of -1
    if z3dpy.TriGetId(tri) == -1:
        z3dpy.PgDrawTriOutl(tri, [1, 0, 0], screen, pygame)
    else:
        z3dpy.PgDrawTriFL(tri, screen, pygame)
```