I'm working on re-writing render functions in C++ to speed up the engine. The original functions will remain.

Say we have a basic draw loop:
```python
z3dpy.AddThing(myCharacter)

while True:
    for tri in z3dpy.Raster():
        z3dpy.PgDrawTriFL(tri, screen, pygame)
```

To use the extension, replace AddThing with CAddThing, and Raster with CRaster.

```python
z3dpy.CAddThing(myCharacter)

while True:
    for tri in z3dpy.CRaster():
        z3dpy.PgDrawTriFL(tri, screen, pygame)
```