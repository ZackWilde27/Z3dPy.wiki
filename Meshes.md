```python
# Mesh(triTuple, x, y, z)
myMesh = zp.Mesh((thatTri, theOtherTri), 1.0, 2.0, 3.0)

# LoadMesh(filename, *x, *y, *z, *sclX, *sclY, *sclZ)
myMesh = zp.LoadMesh("directory-to-obj.obj")
```

Meshes contain all the triangles that make up an object, as well as storing it's own information.

## Colour

Each mesh has a unique colour, this is copied to it's triangles when rastering.

```python
zp.MeshSetColour(myMesh, [255, 0, 0])

# then...

for tri in zp.RasterMeshList([myMesh]):
    print(zp.TriGetColour(tri))

    # DrawTriS() will use this colour to "shade" a triangle
    zp.PgDrawTriS(tri, zp.TriGetNormal(tri)[2], screen, pygame)
```
![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/6c60f1cf-278d-4944-8b99-4ba88c6d3062)

If materials are exported with your OBJ, LoadMesh() will separate each material into it's own mesh, returning a list.

<br>

## Id

Meshes also have their own id, which is copied to the triangles, meant for shader setups.

When drawing Things, each mesh's id is used, not the Thing's id.

```python
zp.MeshSetId(myMesh, 2)

# Then...

for tri in zp.RasterMeshList([myMesh]):
    print(zp.TriGetId(tri))

    # Drawing certain things differently can be done like so:
    match zp.TriGetId(tri):
        case 0:
            # Dynamic Flat Lighting
            zp.TkDrawTriFL(tri, canvas)
        case 1:
            # Simple Z shading
            zp.TkDrawTriF(tri, zp.TriGetNormal(tri)[2], canvas)
        case 2:
            # Baked lighting
            zp.TkDrawTriFLB(tri, canvas)
```