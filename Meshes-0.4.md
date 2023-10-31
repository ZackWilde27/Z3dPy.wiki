# z3dpy.Mesh(triList, vPos)

## Properties
- tris
<br>

- position
<br>

- rotation
<br>

- id<br>copied to the triangles, so you can test where a given triangle came from.
<br>

- cull<br>wether or not back-facing triangles are culled.
<br>

- shader<br>the function that determines the output colour for each triangle when rendering.
<br>

- frame<br>if -1, it's a static mesh, if 0 or above, an aniMesh, and this is the current frame.
<br>

## Functions
- SetColour(vColour)<br>Sets the colour of all the triangles in a mesh.

<br><br>

```python
myMesh = z3dpy.Mesh((thatTri, theOtherTri), [1.0, 2.0, 3.0])
```

Meshes contain all the triangles that make up an object, as well as storing some extra information, like colour.

<br>

## LoadMesh

To load a mesh from an OBJ file, use LoadMesh()
```python
# LoadMesh(filename, *vPos, *VScale)
myMesh = z3dpy.LoadMesh("directory-to-obj.obj", [0.0, 0.0, 0.0], [1.0, 1.0, 1.0])
```

- N-gons are triangulated automatically
- UVs are supported, kinda.

<br>

## Shader
Each mesh has a shader property, which determines the output colour of each triangle.

The built-in options are SHADER_UNLIT, SHADER_SIMPLE, SHADER_DYNAMIC, and SHADER_STATIC

but really a shader is just a function that takes a tri and returns a colour for that tri.
```python
def MyShader(tri)
    return zp.TriGetColour(tri)
```
<br>

## Colour

Each mesh has it's own colour. To make objects with multiple colours, separate them into pieces to be coloured separately.

```python
myMesh.SetColour([255, 0, 0])

# then...

for tri in z3dpy.RenderMeshList([myMesh]):
    print(z3dpy.TriGetColour(tri))

    # DrawTriS() will use this colour to "shade" a triangle
    z3dpy.PgDrawTriS(tri, z3dpy.TriGetNormal(tri)[2], screen, pygame)
```

If materials are exported with your OBJ, LoadMesh() will separate each material into it's own mesh, returning a list.

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/6c60f1cf-278d-4944-8b99-4ba88c6d3062)

```python
myMeshList = z3dpy.LoadMesh("dir-to-obj-with-mat.obj")
# LoadMesh automatically colours the meshes based on the mtl file

myThing = z3dpy.Thing(myMeshList, [0, 0, 0])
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