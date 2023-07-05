I'll be explaining the various stages of the render pipeline:

```python
def MyRenderPipeline(mesh):

    transformed = z3dpy.TransformTris(zp.MeshGetTris(mesh), zp.GetMeshRot(mesh))

    translated = z3dpy.TranslateTris(transformed, zp.GetMeshPos(mesh))

    viewed = z3dpy.ViewTris(translated)

    projected = z3dpy.ProjectTris(viewed)

    return projected
```

Transform rotates all triangles of a mesh, given the angle. This is done first while it's still at 0, 0, 0 so we can rotate objects around their origin.

Translate moves all the triangles in world space to their given coordinates.

View will move and distort triangles so that they appear in front of our camera, like they would if the camera was actually the one moving.

Project takes the View triangles, and flattens them to produce a 2D version for the screen.

<br>

You could sacrifice or modify these stages for the sake of speed, as Transform and Translate only apply to movable things.

<br>

Some tasks are best suited for specific stages of the pipeline. For example, depth calculations should be done after View, and before Project so we can simply test the Z value.