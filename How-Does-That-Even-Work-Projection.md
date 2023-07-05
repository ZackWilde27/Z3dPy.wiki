On a mission for speed, I wrote code to find constants that could re-create the projection matrix's results.

I call it: How-Does-That-Even-Work Projection

By default, the FOV is 90, but to calculate the constants for other FOVs, call FindHowVars()

```python
# FindHowVars(FOV, *aspect)
z3dpy.FindHowVars(75)
```

<br>

Aspect ratio can also be changed with the optional parameter:
<br>
Put height over width as a fraction, so 21:9 becomes 9/21
```python
z3dpy.FindHowVars(75, 9/21)
```

<br>

FindHowVars() takes some time, so afterwards, take note of the printed results and call SetHowVars() instead

```python
# The results for an fov of 75
z3dpy.SetHowVars(0.733063872892536, 1.303224560042964)
```

