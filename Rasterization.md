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

        for i in zp.ViewTriangles(translated):
            # Code that runs for each viewed triangle

            viewed.append(i)

    viewed.sort(reverse = True, key = zp.triSort)    
    projected = zp.ProjectTriangles(viewed)
        for s in projected:
            # Code that runs for each projected triangle

    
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