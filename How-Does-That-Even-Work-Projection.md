On a mission for speed, I've written a program to find a single multiplier that could re-create the projection matrix's results.

I call it: How-Does-That-Even-Work Projection

By default, the FOV is 90, but to calculate the constants for other FOVs, call FindHowVars()

```python
z3dpy.FindHowVars(75)
```

FindHowVars() takes some time, so afterwards, take note of the results and call SetHowVars() instead

```python
# The results for an fov of 75
z3dpy.SetHowVars(2.3168437616632214, 1.303224615935562)
```

This means that the aspect ratio is locked at 16/9 without some modifications to the module, but it speeds things up so...