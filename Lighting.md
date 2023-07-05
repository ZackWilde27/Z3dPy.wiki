## Dynamic Lighting

Say we have this basic Raster pipeline:
```python
for tri in zp.Raster():
    nrm = z3dpy.TriGetNormal(tri)
    zp.PgDrawTriF(tri, nrm[2], screen, pygame)
```

To enable dynamic lighting, use DrawTriFL() instead

```python
for tri in z3dpy.Raster():
    z3dpy.PgDrawTriFL(tri, screen, pygame)
```

If you run this, everything is dark, because there are no lights yet.

At the start of the script, when defining objects, create lights and append them to the z3dpy.lights list like so:
```python
# Light_Point(x, y, z, strength, radius, colour)
myLight = z3dpy.Light_Point(0, 0, 0, 0.8, 250, (255, 0, 0))

z3dpy.lights.append(myLight)
```

Triangles should be lit by their distance and direction towards the light source.

<br>

## Baked Lighting

Baking lighting will do all of the lighting calculations before the game starts, and save it for cheaply accessing later.

To do baked lighting, assuming the above has been completed, call BakeLighting() after defining the lights, and replace DrawTriFL() with DrawTriFLB()

```python
# Light_Point(x, y, z, strength, radius)
myLight = z3dpy.Light_Point(0, 0, 0, 0.8, 250, (255, 0, 0))

z3dpy.lights.append(myLight)

# BakeLighting(thingList)
z3dpy.BakeLighting([myThing, thatTree, David])
# Or you could put in a layer
# Bakes everything on the third/default layer
z3dpy.BakeLighting(zp.layers[2])

for tri in z3dpy.Raster():
    z3dpy.PgDrawTriFLB(tri, screen, pygame)
```

BakeLighting() has an optional flag to specify expensive lighting calculations, which use ray collisions to create shadows.

```python

# Expensive lighting
z3dpy.BakeLighting(things, True)

# Cheap lighting (default)
z3dpy.BakeLighting(things, False)

```

Keep in mind it is all still flat lighting, so flat-lit shadows may look strange in certain cases.