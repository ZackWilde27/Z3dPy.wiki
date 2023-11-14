# z3dpy.Mesh(triList, vPos)

```python
myMesh = z3dpy.Mesh((thatTri, theOtherTri), [1.0, 2.0, 3.0])
```

## Properties
- tris

- position

- rotation

- id<br>copied to the triangles, so you can test where a given triangle came from.

- colour<br>does not affect the triangles, it's the current colour.

- cull<br>wether or not back-facing triangles are culled.

- shader<br>the function that determines the final colour for each triangle when rendering.

- frame<br>if -1, it's a static mesh, if 0 or above, an aniMesh, and this is the current frame.

## Functions
- SetColour(vColour)<br>Sets the base colour of all the triangles in a mesh.

<br><br>

## LoadMesh

To load a mesh from an OBJ, DAE, or X3D file, use LoadMesh()
```python
# LoadMesh(filename, *vPos, *VScale)
myMesh = z3dpy.LoadMesh("directory-to-mesh.obj", [0.0, 0.0, 0.0], [1.0, 1.0, 1.0])
```

- N-gons are triangulated automatically
- UVs are supported, kinda.

Animated meshes are supported through OBJ sequences or animated obj files.

To load an OBJ sequence or .aobj file, use LoadAniMesh()
```python
# LoadAniMesh(filename, *vPos, *VScale)
# When loading an OBJ sequence, remove the frame number from the name.
# If my objs were called anim1.obj, anim2.obj, etc. Put in anim.obj
myMesh = z3dpy.LoadAniMesh("anim.obj")
```
OBJ sequences will automatically be converted to a .aobj on import, and I've also included a separate script for converting.

<br>

## Shader
Each mesh has a shader property, which determines the output colour of each triangle.

There are 4 built-in options:

### SHADER_UNLIT

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/f19598ed-ab67-4ace-af56-57a1dbca62ca)

The colour of the triangle is untouched.


### SHADER_SIMPLE

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/6d4a4a74-45cd-49d8-ac40-b8f5206e99ee)

The most simple form of shading, isolating one of the triangle's normal's channels.

### SHADER_DYNAMIC or SHADER_STATIC

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/5a68ae65-8bd4-433b-b09b-083c7b77c735)

SHADER_DYNAMIC does lighting calculations per-frame, SHADER_STATIC re-uses the pre-baked shade.


but really a shader is just a function that takes a tri and returns a colour for that tri.
```python
def MyShader(tri):
    return (255, 0, 0)
```
The tri you are given will be a view triangle, I would not recommend drawing the triangle in the shader.

<br>

## Colour
Each mesh has a function to set colour. This will determine the tri's base colour, given to the shader.
```python
myMesh = z3dpy.LoadMesh("z3dpy/mesh/suzanne.obj")
myMesh.SetColour([255, 0, 0])
myMesh.shader = z3dpy.SHADER_SIMPLE
```

<br>

## Id

Meshes also have their own id, which is copied to the triangles, so you can test where a given triangle came from.

When drawing Things, each mesh's id is used, not the Thing's id.

```python
myMesh.id = 2

# Then...

for tri in z3dpy.RenderMeshList([myMesh]):
    print(z3dpy.TriGetId(tri))
```
<br>