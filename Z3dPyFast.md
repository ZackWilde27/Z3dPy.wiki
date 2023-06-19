I'm working on re-writing render functions in C++ to speed up the engine. The original functions will remain.

## "Could not find z3dpyfast"
To install the C++ extension, go into the z3dpyfast folder, and find the pre-compiled version for your OS, or compile the source for your machine

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/fbe7069c-e533-4514-a83c-6ecd8d33755b)

Copy the version for your os to the root folder, alongside z3dpy.py

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/26eecc13-8075-46aa-b6fe-de91893af1a7)

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/9781ab39-e646-4f7a-bd1e-dd70de04dc1a)


## Using z3dpyfast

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