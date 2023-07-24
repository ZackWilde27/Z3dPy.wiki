z3dpyfast is a C++ extension to speed up complex math functions

Right now, only the nightly version has support for z3dpyfast built in.

To add support to the release version, copy and paste these lines at the bottom of z3dpy.py:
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

<br>

## Installing

In the z3dpyfast folder, find the version for your OS and copy it to the root folder, alongside z3dpy.py (You may have to download it from the repo)

<br>

![Screenshot 2023-06-19 123941](https://github.com/ZackWilde27/Z3dPy/assets/115175938/32d7024c-335a-4494-9cae-a7f6c74333f6)

<br>

![Screenshot 2023-06-19 124044](https://github.com/ZackWilde27/Z3dPy/assets/115175938/90280dc7-3e3c-40c9-9102-48ab61701170)

<br>

## Compiling

I've already compiled versions using Windows 11, and Linux Mint but if you are running something else, you may need to compile it manually.

In the same directory as OGScript.cpp, create a new python file called setup.py

setup.py should look like this:
```python
from setuptools import setup, Extension

sfc_module = Extension('z3dpyfast', sources = ['OGScript.cpp'])

setup(
    name="z3dpyfast",
    version="0.2.0",
    description="Z3dPy C++ Functions",
    ext_modules=[sfc_module]
)
```

Next, open a terminal in the same directory and run this command:
```
python3 setup.py install
```
The way you invoke python may differ on your OS, but the command is the same.

*If you get an error during building, it could be that setuptools has a different name in your version of Python*

On completing, z3dpyfast will be installed in the global site-packages, so z3dpy should have no trouble finding it.

The extension's location should be displayed during install, if there's some way to send me the file so I can include it in the main repo, that'd be much appreciated.
