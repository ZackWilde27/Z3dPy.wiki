## Dynamic Lighting

Say we have this basic Raster pipeline:
```python
for tri in zp.RasterThings(things):
    zp.PgDrawTriangleF(tri, zp.TriangleGetNormal(tri)[2], screen, pygame)
```

To enable dynamic lighting, use DrawTriangleS() with FlatLighting() as the shade

```python
for tri in z3dpy.RasterThings(things):
    z3dpy.PgDrawTriangleS(tri, zp.FlatLighting(tri), screen, pygame)
```

If you run this, everything is dark, because there are no lights yet.

At the start of the script, when defining objects, create lights and append them to the z3dpy.lights list like so:
```python
# Light_Point(x, y, z, strength, radius)
myLight = z3dpy.Light_Point(0, 0, 0, 0.5, 250)

z3dpy.lights.append(myLight)
```

Triangles should be lit by their distance and direction towards the light source.

## Baked Lighting

To do baked lighting, assuming the above has been completed, call BakeLighting() after defining the lights, and replace FlatLighting() with FlatLightingBaked()

```python
# Light_Point(x, y, z, strength, radius)
myLight = z3dpy.Light_Point(0, 0, 0, 0.5, 250)

z3dpy.lights.append(myLight)

z3dpy.BakeLighting(things)

#...

for tri in z3dpy.RasterThings(things):
    z3dpy.PgDrawTriangleS(tri, zp.FlatLightingBaked(tri), screen, pygame)
```