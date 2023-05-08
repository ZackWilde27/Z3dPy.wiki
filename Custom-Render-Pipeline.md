# Custom Render Pipeline
Function Version

<br>

This page goes over how to code the render pipeline. An explanation of what each stage does can be found on the <a href="https://github.com/ZackWilde27/Z3dPy/wiki/Rasterization">Rasterization</a> page

This example will borrow from Getting Started, so here's the code so far:

```python
import z3dpy as zp
import pygame

pygame.init()
screen = pygame.display.set_mode((1280, 720))
clock = pygame.time.Clock()

# Create our camera (x, y, z, width, height)
myCamera = zp.Camera(0, 0, 0, 1280, 720)

myList = []

# Use the LoadMesh function to load an OBJ file
myList.append(zp.Thing([zp.LoadMesh("engine/mesh/susanne.obj", 0, 0, 0)], 0, 0, 2)

# Raster Loop
done = False

while not done:
    # PyGame Stuff
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            done = True
            
    clock.tick(30)
    screen.fill("black")
    
    for tri in zp.RasterThings(myList, myCamera):

        normal = zp.TriangleGetNormal(tri)
        
        # Draw the triangle to the screen, placing the light source between -Y and -Z
        zp.DrawTriangleS(tri, screen, (-normal[2] + -normal[1]) / 2, pygame)

    pygame.display.flip()
```
<br>

Now, instead of rastering all the triangles at once, we can split it up into the various stages:

```python

def CustomRenderPipeline(thingList, camera):
    zp.SetInternalCamera(camera)
    projected = []
    for t in thingList:
        # Code that runs for each thing

        for m in t[0]:
            # Code that runs for each mesh

            transformed = zp.TransformTriangles(m[0], zp.GetMeshRot(m))
            for t in transformed:
                # Code that runs for each transformed triangle

            translated = zp.TranslateTriangles(transformed, zp.GetMeshPos(m))
            for r in translated:
                # Code that runs for each translated triangle

            viewed = zp.ViewTriangles(translated)
            for i in viewed:
                # Code that runs for each viewed triangle
        
            for s in zp.ProjectTriangles(viewed):
                # Code that runs for each projected triangle

                # Gathering all triangles for the end
                projected.append(s)

    projected.sort(key = zp.triSort)
    return projected
```
The built-in raster functions do quite a lot of extra features that speed things up, like clipping, and making sure that triangles facing away from the camera are not rendered.

```python
def CustomRenderPipeline(thingList, camera):
    zp.SetInternalCamera(camera)
    projected = []
    viewed = []
    for th in thingList:

        for m in th[0]:

            for t in = zp.ViewTriangles(zp.TranslateTriangles(zp.TransformTriangles(m[0], zp.GetMeshRot(m)), zp.GetMeshPos(m)))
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