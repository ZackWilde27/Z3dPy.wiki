z3dpyfast is a C++ extension to speed up complex math functions

The new version is part of 0.2.9+, but to enable support for z3dpyfast in 0.2.8, paste these lines at the bottom of z3dpy.py:
```python
try:
    import z3dpyfast
except:
    print("z3dpyfast is not installed.")
else:
    # Instead of having separate C functions, z3dpyfast
    # replaces the Python functions
    DistanceBetweenVectors = z3dpyfast.DistanceBetweenVectors
    DirectionBetweenVectors = z3dpyfast.DirectionBetweenVectors
    ShortestPointToPlane = z3dpyfast.ShortestPointToPlane
    VectorUVIntersectPlane = z3dpyfast.VectorUVIntersectPlane
    RotTo = z3dpyfast.RotTo
    GetNormal = z3dpyfast.GetNormal
    print("z3dpyfast loaded.")
```

### Installing

In the z3dpyfast folder, find the version for your OS and copy it to the root folder, alongside z3dpy.py

<br>

![Screenshot 2023-06-19 123941](https://github.com/ZackWilde27/Z3dPy/assets/115175938/32d7024c-335a-4494-9cae-a7f6c74333f6)

<br>

![Screenshot 2023-06-19 124044](https://github.com/ZackWilde27/Z3dPy/assets/115175938/90280dc7-3e3c-40c9-9102-48ab61701170)
