Materials determine how the triangles of a Mesh are rendered, so the colour can be passed un-altered into the draw function, and the material can be swapped out however.

```python
myMesh.material = z3dpy.MATERIAL_SIMPLE

def ThatFunction():
    myMesh.material = z3dpy.MATERIAL_DYNAMIC

# Then during the draw loop...
    for tri in z3dpy.RenderMeshList([myMesh]):
        # The colour is pre-set based on the material of the mesh it came from
        pygame.draw.polygon(surface, z3dpy.TriGetColour(tri), z3dpy.FormatTri(tri, False))

```

Materials have 3 shader functions that are performed on different stages of the render pipeline.
- Local: Shader is run before transformations
- World: Shader is run after transformations
- View: Shader is run after transformations
```python
# A shader is a function that takes a tri and returns a colour for it
def MyShader(tri):
    return z3dpy.TriGetColour(tri)

# Material(*local, *world, *view)
myMaterial = z3dpy.Material(world = MyShader)
```