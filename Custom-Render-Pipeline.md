# Custom Render Pipeline

This example will borrow from Getting Started, so here's the code so far:

```python
import z3dpy
import pygame

pygame.init()
screen = pygame.display.set_mode((1280, 720))
clock = pygame.time.Clock()

# Create our camera (x, y, z, width, height, fov, nearClip, farClip)
myCamera = z3dpy.Camera(0, 0, 0, 1280, 720, 90, 0.1, 1500)

myMeshList = []

# Use the LoadMesh function to load an OBJ file
myMeshList.append(z3dpy.LoadMesh("n.obj", 0, 0, 2))

# Raster Loop
done = False

while not done:
    # PyGame Stuff
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            done = True
            
    clock.tick(30)
    screen.fill("black")
    
    # Pass our list of meshes and camera info to the rasterizer, it'll return a list of points to draw on our screen
    for tri in z3dpy.RasterTriangles(myMeshList, myCamera):
        
        # Draw the triangle to the screen, using the Z as our light direction
        pygame.draw.polygon(screen, (max(tri.normal.z, 0) * 255, max(tri.normal.z, 0) * 255, max(tri.normal.z, 0) * 255), [(tri.p1.x, tri.p1.y), (tri.p2.x, tri.p2.y), (tri.p3.x, tri.p3.y)])

    # Update display
    pygame.display.flip()
```
<br>

Now, instead of rastering all the triangles at once, we can split it up into the various stages:
TransformTriangles() rotates the mesh, so I would recommend putting in the mesh rotation
TranslateTriangles() moves the mesh, so I would recommend putting in the mesh position
ViewTriangles() converts world space into camera space, so all vectors are between -1 and 1
ProjectTriangles() converts 3D into 2D for drawing to our screen.
<br>

```python
while not done:
    # PyGame Stuff
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            done = True
            
    clock.tick(30)
    screen.fill("black")

    transformed = []
    translated = []
    viewed = []
    projected = []
    for mesh in myMeshList:
        # Code that runs for each mesh

        transformed = z3dpy.TransformTriangles(mesh.tris, mesh.rot, myCamera)
        for t in transformed:
            # Code that runs for each transformed triangle

        translated = z3dpy.TranslateTriangles(transformed, mesh.pos, myCamera)
        for r in translated:
            # Code that runs for each translated triangle

        viewed = z3dpy.ViewTriangles(translated, myCamera)
        for i in viewed:
            # Code that runs for each viewed triangle

        projected = z3dpy.ProjectTriangles(viewed, myCamera)
        for i in projected:
            # Code that runs for each projected triangle

            # Draw the projected triangle to the screen, colouring with normal
            pygame.draw.polygon(screen, (max(i.normal.x, 0) * 255, max(i.normal.y, 0) * 255, max(i.normal.z, 0) * 255), [(i.p1.x, i.p1.y), (i.p2.x, i.p2.y), (i.p3.x, i.p3.y)])

    # Update display
    pygame.display.flip()
    myMeshList[0].rot.x += 0.2
    myMeshList[0].rot.y += 0.4
    myMeshList[0].rot.z += 0.14
```
<br>

The master function does a dot product and Cull check to make sure that triangles are only drawn when they should be, as well as sorting the list of triangles based on depth afterwards. The code would look like this:
<br>

```python
for mesh in myMeshList:

    transformed = z3dpy.TransformTriangles(mesh.tris, mesh.rot, myCamera)

    for r in z3dpy.TranslateTriangles(transformed, mesh.pos, myCamera):
        if z3dpy.VectorDoP(r.normal, z3dpy.Vector(0, 0, 1)) <= 0.3:
            translated.append(r)

    for i in z3dpy.ViewTriangles(translated, myCamera):
        if z3dpy.TriangleCullTest(i, 0.5)
            viewed.append(i)

    projected = z3dpy.ProjectTriangles(viewed, myCamera)

    # Sorting triangles based on depth to camera
    projected.sort(key = z3dpy.triSort)
        
    for i in projected:
            
        # Draw the projected triangle to the screen, using the Z as our light direction
        pygame.draw.polygon(screen, (max(i.normal.x, 0) * 255, max(i.normal.y, 0) * 255, max(i.normal.z, 0) * 255), [(i.p1.x, i.p1.y), (i.p2.x, i.p2.y), (i.p3.x, i.p3.y)])
```