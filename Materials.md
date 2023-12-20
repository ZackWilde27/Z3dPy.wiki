# z3dpy.Material( *local, *world, *view )

```python
myMaterial = z3dpy.Material(world = z3dpy.SHADER_DYNAMIC)
```

## Properties
- local<br>The shader performed before the transform stage

- world<br>The shader performed after the transform stage

- view<br>The shader performed after the view stage

<br>

Materials determine how the triangles of a Mesh are coloured, so the colour can be passed un-altered into the draw function, and the material can be swapped out however.

```python
myMesh.material = z3dpy.MATERIAL_SIMPLE

def ThatFunction():
    myMesh.material = z3dpy.MATERIAL_DYNAMIC

# Then during the draw loop...
    for tri in z3dpy.RenderMeshList([myMesh]):
        # The colour is pre-set based on the material of the mesh it came from
        pygame.draw.polygon(surface, z3dpy.TriGetColour(tri), z3dpy.FormatTri(tri, False))

```

<br>

## Built-in Options:

### MATERIAL_UNLIT
The colour of the triangle is untouched.

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/f19598ed-ab67-4ace-af56-57a1dbca62ca)
<br>

### MATERIAL_SIMPLE
The most simple form of shading, isolating one of the triangle's normal's channels.

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/6d4a4a74-45cd-49d8-ac40-b8f5206e99ee)
<br>

### MATERIAL_DYNAMIC or MATERIAL_STATIC
MATERIAL_DYNAMIC does lighting calculations per-frame, MATERIAL_STATIC re-uses the pre-baked shade.

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/5a68ae65-8bd4-433b-b09b-083c7b77c735)

<br>

## Custom Materials

A shader is a function that takes a tri and returns a colour for it

For example, a shader that returns the normal of a triangle as a colour.
```python
def MyShader(tri):
    colour = z3dpy.VectorMulF(z3dpy.GetNormal(tri), -255)
    return z3dpy.VectorMaxF(colour, 0)
```

Putting this shader in either local, world, or view will give different results.
```python
# You can either pick a stage or make it multi-stage
myMaterial = z3dpy.Material(world = MyShader)
```

https://github.com/ZackWilde27/Z3dPy/assets/115175938/48ba9820-aefe-4653-aefc-8abb1358baa7

*I've placed the camera to look down the X axis, so that the difference between world and view is clear.*
