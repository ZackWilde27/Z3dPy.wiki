# z3dpy.Mesh(triList, vPos)

```python
myMesh = z3dpy.Mesh((thisTri, thatTri), [1.0, 2.0, 3.0])
```

## Properties
- tris

- position

- rotation<br>measured in degrees.

- scale

- id<br>copied to the triangles, so you can test where a given triangle came from.

- colour<br>the current colour, set during SetColour().

- cull<br>wether or not back-facing triangles are culled.

- visible

- material<br>the group of functions that determine the final colour for each triangle when rendering.

- frame<br>if -1, it's a static mesh, if 0 or above, the current frame of an animated mesh.

## Functions
- SetColour(vColour)<br>Sets the colour of the triangles in a mesh, which are given to the shaders.

<br><br>

## LoadMesh

To load a mesh from an OBJ, DAE, or X3D file, use LoadMesh()
```python
# LoadMesh(filename, *vPos, *VScale)
myMesh = z3dpy.LoadMesh("directory-to-mesh.obj", [0.0, 0.0, 0.0], [1.0, 1.0, 1.0])
```

- N-gons are triangulated automatically
- UVs are supported, kinda.

<br>

If an OBJ file is exported with materials, LoadMesh() will automatically separate it and return a list of meshes, with their colours determined by the mtl file.

<br>

Animated meshes are supported through OBJ sequences or animated obj files.

To load an OBJ sequence or AOBJ file, use LoadAniMesh()
```python
# LoadAniMesh(filename, *vPos, *VScale)
# When loading an OBJ sequence, remove the frame number from the name.
# If my objs were called anim1.obj, anim2.obj, etc. Put in anim.obj
myMesh = z3dpy.LoadAniMesh("anim.obj")
```
OBJ sequences will automatically be converted to an AOBJ on import, and I've also included a separate script for converting.

<br>

## Material
Each mesh has a material property, which determines the output colour of each triangle.

There are 4 built-in options:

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

A material is a group of shaders performed at different stages of rendering, and shader is just a function that takes a tri and returns it's final colour
```python
def MyShader(tri):
    return (255, 0, 0)

# local - shader is run before any transformations
# world - shader is run after transformations
# view - shader is run after the view stage
myMaterial = z3dpy.Material(world = MyShader)

# You can pick a stage, or make it multi-stage
myOtherMaterial = z3dpy.Material(world = z3dpy.SHADER_DYNAMIC, view = MyShader)

myMesh.material = myMaterial
```

<br>

## Id

Meshes also have their own id, which is copied to the triangles for testing where it came from

```python
myMesh.id = 2

# Then...

for tri in z3dpy.RenderMeshList([myMesh]):
    print(z3dpy.TriGetId(tri))
```
<br>