# Custom Render Pipeline
Function Version

<br>

This page goes over how to code the render pipeline. An explanation of what each stage does can be found on the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Rasterization">Rasterization</a> page

The original pipeline is easy to use but doesn't offer much control

```python
for tri in zp.RasterMeshList([myMesh], myCamera):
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

            for i in zp.ViewTriangles(translated):
                # Code that runs for each viewed triangle

                viewed.append(i)

    viewed.sort(reverse = True, key = zp.triSort)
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
    projected = []
    viewed = []
    for th in thingList:

        for m in th[0]:

            for t in = zp.ViewTriangles(zp.TranslateTriangles(zp.TransformTriangles(m[0], zp.MeshGetRot(m)), zp.MeshGetPos(m)))
                # Code that runs for each viewed triangle

                if zp.VectorDoP(zp.GetNormal(c), zp.Vector(0, 0, 1) < 0.1):
                    for r in zp.TriangleClipAgainstZ(c):
                        viewed.append(r)

    viewed.sort(reverse=True, key=zp.triSort)
        
    for i in zp.ProjectTriangles(viewed):
        for s in zp.TriangleClipAgainstScreenEdges(i):
            projected.append(s)

    return projected
```