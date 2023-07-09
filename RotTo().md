RotTo(vRot, VTarget) simply rotates a vector, but it has a few use-cases:

### Forward, Up, and Right Vectors

To get a directional vector relative to anything, plug in it's rot, and the desired direction.

```python
# Get the forward vector of a Thing:
forward = z3dpy.RotTo(z3dpy.ThingGetRot(myThing), [0, 0, 1])

# Get the up vector of a Mesh:
up = z3dpy.RotTo(z3dpy.MeshGetRot(myMesh), [0, -1, 0])

# Get the right vector of a Mesh inside a Thing:
rot = z3dpy.VectorAdd(z3dpy.MeshGetRot(myMesh), z3dpy.ThingGetRot(myThing))
right = z3dpy.RotTo(rot, [1, 0, 0])
```

### Rotating Vectors

It can also be used the other way around to add rotation.

```python
# Rotating the camera's target direction
newDir = z3dpy.RotTo([1, 2, 3], z3dpy.CamGetTargetDir(myCam))
```