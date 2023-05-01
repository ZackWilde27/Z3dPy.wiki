I'll be explaining the various stages of the custom render pipeline:

```python
def RasterTriangles(meshList, camera):
    SetInternalCamera(camera)
    projected = []
    for m in meshList:
        translated = []
        for c in ViewTriangles(TranslateTriangles(TransformTriangles(m, m.rot), m.pos)):
            for r in TriangleClipAgainstPlane(Vector(0, 0, camera.nc), Vector(0, 0, 1), c):
                translated.append(r)

        for i in ProjectTriangles(translated):
            for p in TriangleClipAgainstPlane(Vector(0, 0, 0), Vector(0, 1, 0), i):
                for s in TriangleClipAgainstPlane(Vector(0, intCam.scrH - 1, 0), Vector(0, -1, 0), p):
                    for z in TriangleClipAgainstPlane(Vector(0, 0, 0), Vector(1, 0, 0), s):
                        for y in TriangleClipAgainstPlane(Vector(intCam.scrW - 1, 0, 0), Vector(-1, 0, 0), z):
                            y.colour = m.colour
                            y.id = m.id
                            projected.append(y)

    projected.sort(key = triSort)
    return projected
```

Transform rotates the mesh, given it's angles. This is done first while it's still at 0, 0, 0 so we can rotate around the origin.

Translate moves the rotated mesh in world space to wherever it's supposed to be located.

View will move all triangles so that they appear in front of our camera, like they would if the camera was actually the one moving.

Projected takes the View triangles, and flattens them to produce a 2D version.


Some tasks are best suited for specific stages of the pipeline. For example, depth calculations should be done after View, and before Project so we can simply test it's Z value.

You may have noticed already that the projected triangles are being sorted by their depth, which doesn't make any sense, but it's the only way that works for some reason.