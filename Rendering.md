## Functions

Rendering can be done automatically with different functions depending on what you need.

```python
for tri in Render(*sort_key, *b_reverse):
    # Renders all things in z3dpy.layers, and each emitter's particles in z3dpy.emitters

for tri in DebugRender(*train, *sortKey, *bReverse, *clearRays):
    # Visualizes light sources, hitboxes, rays, emitters, dots, and trains.

for tri in RenderMeshList(meshList, *sortKey, *bReverse):
    # Raster a list of meshes

for tri in RenderThings(things, *emitters, *sortKey, *bReverse):
    # Raster a list of things. Automatically renders static based on thing's isMovable
```

Each tri will have pre-calculated normals, and world-position. Colour and id will be based on the mesh it came from.

<br>

## SortKey and bReverse

The function for sorting, and whether or not to reverse. There are 3 built-in sort keys:
- TriSortAverage (default) <br>
    Sorts by the center point of each triangle

- TriSortClosest <br>
    Sorts by the closest point to the camera

- TriSortFurthest <br>
    Sorts by the furthest point from the camera

bReverse will reverse sorting. Normally it should be True so that triangles are drawn back to front

<br>

## Internal List

Render() uses an internal list of things, which can be manipulated with AddThing() and RemoveThing()
```python
z3dpy.AddThing(myCharacter)
z3dpy.AddThings([thatTree, thatOtherTree])
z3dpy.RemoveThing(thatOtherTree)
```