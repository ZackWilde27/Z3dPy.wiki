# z3dpy.Mesh(triList, x, y, z)

```python
# Mesh(triTuple, x, y, z)
myMesh = z3dpy.Mesh((thatTri, theOtherTri), 1.0, 2.0, 3.0)

# LoadMesh(filename, *x, *y, *z, *sclX, *sclY, *sclZ)
myMesh = z3dpy.LoadMesh("directory-to-obj.obj", 0.0, 0.0, 0.0, 1.0, 1.0, 1.0)
```

Meshes contain all the triangles that make up an object, as well as storing it's own information.

<br>

## Colour

Each mesh has a unique colour, this is copied to it's triangles when rastering.

```python
z3dpy.MeshSetColour(myMesh, [255, 0, 0])

# then...

for tri in z3dpy.RasterMeshList([myMesh]):
    print(z3dpy.TriGetColour(tri))

    # DrawTriS() will use this colour to "shade" a triangle
    z3dpy.PgDrawTriS(tri, z3dpy.TriGetNormal(tri)[2], screen, pygame)
```
![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/6c60f1cf-278d-4944-8b99-4ba88c6d3062)

If materials are exported with your OBJ, LoadMesh() will separate each material into it's own mesh, returning a list.

```python
myMeshList = z3dpy.LoadMesh("dir-to-obj-with-mat.obj")

# Colour each material
z3dpy.MeshSetColour(myMeshList[0], [255, 0, 0])
z3dpy.MeshSetColour(myMeshList[1], [0, 255, 0])
z3dpy.MeshSetColour(myMeshList[2], [0, 0, 255])

myThing = z3dpy.Thing(myMeshList, 0, 0, 0)
```

<br>

## Id

Meshes also have their own id, which is copied to the triangles, meant for shader setups.

When drawing Things, each mesh's id is used, not the Thing's id.

```python
zp.MeshSetId(myMesh, 2)

# Then...

for tri in z3dpy.RasterMeshList([myMesh]):
    print(z3dpy.TriGetId(tri))

    # Drawing certain things differently can be done like so:
    match z3dpy.TriGetId(tri):
        case 0:
            # Dynamic Flat Lighting
            z3dpy.TkDrawTriFL(tri, canvas)
        case 1:
            # Simple Z shading
            z3dpy.TkDrawTriF(tri, zp.TriGetNormal(tri)[2], canvas)
        case 2:
            # Baked lighting
            z3dpy.TkDrawTriFLB(tri, canvas)
```

<br>