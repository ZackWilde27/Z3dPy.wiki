# z3dpy.Ray(vStartPos, vEndPos)

Rays are used for debugging, and collisions.

```python
start = z3dpy.CameraGetPos(myCamera)
end = z3dpy.ThingGetPos(myCharacter)

myRay = z3dpy.Ray(start, end)

print(z3dpy.RayGetDirection(myRay))
```

<br>

## Drawing

To draw rays, add them to the internal rays list, then call DebugRaster()

```python
# Rays in the global list will be drawn with DebugRaster()
z3dpy.rays.append(myRay)

for tri in z3dpy.DebugRaster():
    # Debug items will have an id of -1
    if z3dpy.TriGetId(tri) == -1:
        # DrawTriOutl() converts 0-1 to 0-255
        z3dpy.PgDrawTriOutl(tri, [1, 0, 0], screen, pygame)
    else:
        z3dpy.PgDrawTriFL(tri, screen, pygame)
```

<br>

## Collisions

For collisions, use RayIntersect functions.

```python
hit = z3dpy.RayIntersectThingSimple(myRay, myCharacter)
# Hit: [0] is wether or not it hit. [1] is location, [2] is distance, and [3] is normal
if hit[0]:
    print(hit[1])

hit = z3dpy.RayIntersectThingComplex(myRay, thatTree)
if hit[0]:
    print(hit[2])

hit = z3dpy.RayIntersectMesh(myRay, myMesh)
if hit[0]:
    print(hit[3])

hit = z3dpy.RayIntersectTri(myRay, thatTri)
if hit[0]:
    print("Yep")
```

Simple will check for collisions using the triangles of the hitbox

Complex will check for collisions using the triangles of the mesh