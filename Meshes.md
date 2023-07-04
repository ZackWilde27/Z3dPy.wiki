```python
# Mesh(triTuple, x, y, z)
myMesh = zp.Mesh((thatTri, theOtherTri), 1.0, 2.0, 3.0)

# Constructing meshes manually is great and all, but there's also a LoadMesh() function for OBJs:
myMesh = zp.LoadMesh("directory-to-obj.obj", 1.0, 2.0, 3.0)
```

Meshes contain all the triangles that make up an object, as well as storing it's own information.

Each mesh has a unique colour, this is copied to it's triangles when rastering.

```python
zp.MeshSetColour(myMesh, [255, 0, 0])

# then...

for tri in zp.RasterMeshList([myMesh]):
    print(zp.TriGetColour(tri))
    # result: [255, 0, 0]

    # DrawTriS() will use this colour to "shade" a triangle
    zp.PgDrawTriS(tri, zp.TriGetNormal(tri)[2], screen, pygame)
```

Meshes also have their own id, which is copied to the triangles, meant for developers wanting to draw certain meshes differently.

When drawing Things, each mesh's id is used, not the Thing's id.

```python
zp.MeshSetId(myMesh, 2)

# Then...

for tri in zp.RasterMeshList([myMesh]):
    print(zp.TriGetId(tri))
    # result: 2

    # It's meant to be used in a match for easy shader setups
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