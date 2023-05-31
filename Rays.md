# z3dpy.Ray(vStartPos, vEndPos)

Rays are used for debugging till I fix the ray collision logic.

```python
start = z3dpy.CameraGetPos(myCamera)
end = z3dpy.ThingGetPos(myCharacter)

# Rays in the global list will be drawn with DebugRaster()
z3dpy.rays.append(z3dpy.Ray(start, end))

for tri in z3dpy.DebugRaster():
    # Debug triangles, like rays and lights will have an id of -1
    if z3dpy.TriGetId(tri) == -1:
        z3dpy.PgDrawTriOutl(tri, [1, 0, 0], screen, pygame)
    else:
        z3dpy.PgDrawTriFL(tri, screen, pygame)
```