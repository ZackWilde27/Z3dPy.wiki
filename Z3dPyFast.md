z3dpyfast is Z3dPy's raster functions re-written in C++ to speed up the engine.

Say we have this Python setup:
```python
z3dpy.AddThing(myCharacter)

for tri in z3dpy.Raster():
    z3dpy.PgDrawTriFL(tri, screen, pygame)
```

To use the C++ extension, replace AddThing with CAddThing, and Raster with CRaster.

```python
z3dpy.CAddThing(myCharacter)

for tri in z3dpy.CRaster():
    z3dpy.PgDrawTriFL(tri, screen, pygame)
```

View stage and Z clip functions are still handled by Python, so the speed boost is limited as of now.