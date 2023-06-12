DebugRaster() will visualize rays, lights, and hitboxes, for debugging.

Debug triangles will have an id of -1, so drawing them differently can be done in two ways:

```python
for tri in z3dpy.DebugRaster():
    if z3dpy.TriGetId(tri) == -1:
        # Drawing debug things with a red outline
        z3dpy.PgDrawTriOutl(tri, [1, 0, 0], screen, pygame)
    else:
        # Normal drawing
        z3dpy.PgDrawTriFL(tri, screen, pygame)
```

If you already have a shader setup going, add a case for -1

```python
for tri in z3dpy.DebugRaster():
   match z3dpy.TriGetId(tri):
       case -1:
           z3dpy.PgDrawTriOutl(tri, [1, 0, 0], screen, pygame)
       case 0:
           # Flat Lit
           z3dpy.PgDrawTriFL(tri, screen, pygame)
       case 1:
           # Simple Z Shading
           z3dpy.PgDrawTriF(tri, z3dpy.TriGetNormal(tri)[2], screen, pygame)
       #...
```

Debug will visualize the rays in the z3dpy.rays list, and the lights in the z3dpy.lights list.

```python
# Ray(startPos, endPos)
newRay = z3dpy.Ray(z3dpy.CameraGetPos(myCamera), z3dpy.ThingGetPos(myCharacter))

z3dpy.rays.append(newRay)

# Light_Point(x, y, z, FStrength, fRadius)
newLight = z3dpy.Light_Point(0, 0, 0, 0.1, 500)

z3dpy.lights.append(newLight)
```

It will also draw a Train as a bunch of dots if given.

```python
for tri in z3dpy.DebugRaster(myTrain):
```