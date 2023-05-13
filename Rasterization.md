Rastering is the process of taking a 3D triangle and converting it to 2D for our screen.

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

Transform rotates all triangles of a mesh, given the angle. This is done first while it's still at 0, 0, 0 so we can rotate objects around their origin.

Translate moves all the triangles in world space, given the coordinates.

View will move and distort triangles so that they appear in front of our camera, like they would if the camera was actually the one moving.

Projected takes the View triangles, and flattens them to produce a 2D version of the entire scene.

<br>

You could sacrifice or modify these stages for the sake of speed, as Transform and Translate only apply to movable things.

<br>

Some tasks are best suited for specific stages of the pipeline. For example, depth calculations should be done after View, and before Project so we can simply test the Z value.