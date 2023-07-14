In this case, when I say Rastering I mean taking the 3D triangle and converting it to 2D. Converting triangles into pixels or lines can be found on the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Drawing-Triangles">Drawing Triangles</a> page

## Functions

Rastering can be done automatically with different functions depending on what you need.

```python
for tri in Raster(*sortingMethod, *bReverseSort):
    # Raster the internal list of things

for tri in CRaster(*sortingMethod, *bReverseSort):
    # Raster the internal list of things using the C++ extension

for tri in DebugRaster(*train, *sortingMethod, *bReverseSort):
    # Raster the internal list of things, as well as light sources, hitboxes, and other things.

for tri in RasterMeshList(meshList, *sortingMethod, *bReverseSort):
    # Raster a list of meshes

for tri in RasterThings(thingList, *sortingMethod, *bReverseSort):
    # Raster a list of things. Automatically renders static based on thing's isMovable

for tri in RasterPt1(triangleList, position, rotation, id, colour):
    # Part 1 of the lower-level rastering. Does the Transformation, Translation, and Viewing.

for tri in RasterPt1BF(triangleList, position, id, colour):
    # Part 1 of the lower-level rastering. Skips back-face culling.

for tri in RasterPt1Static(triangleList, position, id, colour):
    # Part 1 of the lower-level rastering. Skips Transformation.

for tri in RasterPt2(triangleList):
    # Part 2 of lower-level rastering. Does the Projection.
```

Or if you want custom rastering, the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Custom-Render-Pipeline">Custom Render Pipeline</a> can be used to replace these functions

Each tri will have pre-calculated normals, and world-position. Colour and Id will be based on the mesh it came from.

<br>

## Sorting Method and bReverseSort

Sorting method is the sort key, it takes a function. There are 3 built-in options:
- triSortAverage
- triSortClosest
- triSortFurthest

bReverseSort will reverse sorting. Should be True, except when using the pixel shaders.

<br>

## Internal List

Raster() uses an internal list of things, which can be manipulated with AddThing() and RemoveThing()
```python
z3dpy.AddThing(myCharacter)

# Note: It'll update when OG is changed.
z3dpy.ThingSetPosX(myCharacter, 5)
```