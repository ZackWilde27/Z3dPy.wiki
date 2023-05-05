I'll be explaining the various stages of the custom render pipeline:

```python
import z3dpy as zp

def CustomRenderPipeline(meshList, camera):
    zp.SetInternalCamera(camera)
    projected = []
    for m in meshList:
        transformed = zp.TransformTriangles(m[0], zp.GetMeshRot(m))
        for t in transformed:
            # Code that runs for each transformed triangle

        translated = zp.TranslateTriangles(transformed, zp.GetMeshPos(m))
        for r in translated:
            # Code that runs for each translated triangle

        viewed = zp.ViewTriangles(translated)
        for i in viewed:
            # Code that runs for each viewed triangle
        
        projected = zp.ProjectTriangles(viewed)
        for s in projected:
            # Code that runs for each projected triangle

    projected.sort(key = zp.triSort)
    return projected
```

Transform rotates the mesh, given it's angles. This is done first while it's still at 0, 0, 0 so we can rotate around the origin.

Translate moves the rotated mesh in world space, given the coordinates.

View will move and distort triangles so that they appear in front of our camera, like they would if the camera was actually the one moving.*

Projected takes the View triangles, and flattens them to produce a 2D version.

<br>

***Even though it looks like the camera is moving and rotating, it's always located at 0, 0, 0, pointing towards the Z axis.**

<br>

Some tasks are best suited for specific stages of the pipeline. For example, depth calculations should be done after View, and before Project so we can simply test the Z value.

You may have noticed already that the projected triangles are being sorted by their depth, which doesn't make any sense, but I've already tried sorting by the view triangles and there's something else I gotta fix first.