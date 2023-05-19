# Custom Render Pipeline
Function Version

<br>

This page goes over how to code the render pipeline. An explanation of what each stage does can be found on the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Rasterization">Rasterization</a> page

The original pipeline is easy to use but doesn't offer much control

```python
for tri in zp.RasterMeshList([myMesh]):
```
<br>

Instead of rastering all the triangles at once, we can split it up into the various stages:

```python

def CustomRenderPipeline(thingList, camera):
    zp.SetInternalCamera(camera)
    projected = []
    for t in thingList:
        # Code that runs for each thing

        for m in t[0]:
            # Code that runs for each mesh

            transformed = zp.TransformTriangles(m[0], zp.MeshGetRot(m))
            for t in transformed:
                # Code that runs for each transformed triangle

            translated = zp.TranslateTriangles(transformed, zp.MeshGetPos(m))
            for r in translated:
                # Code that runs for each translated triangle

            viewed = zp.ViewTriangles(translated)
            for i in viewed:
                # Code that runs for each viewed triangle

    projected = zp.ProjectTriangles(viewed)
    for s in projected:
        # Code that runs for each projected triangle
    
    return projected

# Now, when drawing the screen:
for tri in CustomRenderPipeline([myMesh], myCamera):
```
The built-in raster functions do quite a lot of extra features that speed things up, like clipping, and making sure that triangles facing away from the camera are not rendered.

```python
def CustomRenderPipeline(thingList, camera):
    zp.SetInternalCamera(camera)
    prepared = []
    projected = []
    viewed = []
    for th in thingList:

        for m in th[0]:

            for c in zp.TransformTriangles(m[0], zp.MeshGetRot(m))

                # Comparing the triangle's facing direction to the camera's target
                if zp.VectorDoP(zp.GetNormal(c), zp.CameraGetTargetVector(camera) > -0.4):

                    prepared.append(c)
                    
            for r in zp.ViewTriangles(zp.TranslateTriangles(prepared, zp.MeshGetPos(m)))

                # Clipping triangles behind the camera
                for i in zp.TriangleClipAgainstZ(r):

                    viewed.append(i)

    # Sorting triangles by their center point's distance from the camera
    viewed.sort(reverse=True, key=zp.triSortAverage)
        
    for s in zp.ProjectTriangles(viewed):

        # Clip against the 4 edges of the screen
        for p in zp.TriangleClipAgainstScreenEdges(s):

            projected.append(p)

    return projected
```