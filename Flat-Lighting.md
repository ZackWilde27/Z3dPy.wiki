Say we have this basic Raster pipeline:
```python
for tri in zp.Raster():
    nrm = z3dpy.TriGetNormal(tri)
    zp.PgDrawTriF(tri, nrm[2], screen, pygame)
```

<br>

## Creating Lights
Lights will need to be created at the start of the script, and added to the internal list like so:
```python
# Light_Point(x, y, z, FStrength, fRadius, vColour)
myLight = z3dpy.Light_Point(0.0, 0.0, 0.0, 0.8, 5.0, (255, 0, 0))

# or

# Light_Sun(vDirection, FStrength, unused, vColour)
myLight = z3dpy.Light_Sun((0.0, 0.0, 1.0), 0.8, 0, (255, 0, 0))


z3dpy.lights.append(myLight)
```

In 0.2.8, worldColour has been introduced, which is the ambient lighting. It's normalized so white is [1.0, 1.0, 1.0]
```python
z3dpy.worldColour = (0.1, 0.2, 0.3)
```

<br>

## Drawing

To get dynamic lighting, use DrawTriFL()

```python
for tri in z3dpy.Raster():
    z3dpy.PgDrawTriFL(tri, screen, pygame)
```

<br>

To get baked lighting, call BakeLighting() after defining the lights
```python
z3dpy.lights.append(myLight)

# Whoops, thingList is actually required, sorry about that
z3dpy.BakeLighting([myThing])

# By default, BakeLighting() will use CheapLighting(), with the internal light list, using the whole thingList as shadowcasters,
# but this can be customized

# BakeLighting(thingList, *bExpensive, *lightList, *shadowcasters)
z3dpy.BakeLighting([myThing, myOtherThing], False, [myLight])
```

Then use DrawTriFLB() instead of DrawTriFL()
```python
for tri in z3dpy.Raster():
    z3dpy.PgDrawTriFLB(tri, screen, pygame)
```

<br>

BakeLighting() has an optional flag to specify expensive lighting calculations, which uses ray collisions to create shadows.

shadowcasters is the list of Things that will cast shadows.

```python

# BakeLighting(thingList, *bExpensive, *lightList, *shadowcasters)
z3dpy.BakeLighting([myThing, myOtherThing], True, [myLight], [myOtherThing])

```

Keep in mind, flat-lit shadows may look strange in certain cases.

<br>

## Doing it manually

To do dynamic calculations manually, use CheapLighting() or ExpensiveLighting()

```python
# CheapLighting(tri, *lightList)
lighting = z3dpy.CheapLighting(tri, [myLight])

# It doesn't account for the tri's colour, so it needs to be multiplied.

triColour = z3dpy.VectorMul(z3dpy.TriGetColour(tri), lighting)
```

Now plug the final colour into DrawTriRGB()
```python
z3dpy.PgDrawTriRGB(tri, triColour, screen, pygame)
```

<br>

Baked Lighting is just retriving the baked lighting stored in the triangle.
```python
lighting = z3dpy.TriGetShade(tri)
```

Aside from that, same as dynamic
```python
triColour = z3dpy.VectorMul(z3dpy.TriGetColour(tri), lighting)
z3dpy.PgDrawTriRGB(tri, triColour, screen, pygame)
```