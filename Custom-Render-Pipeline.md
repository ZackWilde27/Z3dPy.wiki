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
    projected = []

    for mesh in myMeshList:
        # Code that happens for each mesh

        transformed = TransformTriangles(mesh.tris, mesh.rot, myCamera)
        for t in transformed:
            # Code that runs for each transformed triangle

        translated = TranslateTriangles(transformed, mesh.pos, myCamera)
        for r in translated:
            #Code that runs for each translated triangle

        projected = ProjectTriangles(translated, myCamera)
        for i in projected:
            #Code that runs for each projected triangle
            
            # Draw the projected triangle to the screen, using the Z as our light direction
            pygame.draw.polygon(screen, (max(i.normal.z, 0) * 255, max(i.normal.z, 0) * 255, max(i.normal.z, 0) * 255), [(i.p1.x, i.p1.y), (i.p2.x, i.p2.y), (i.p3.x, i.p3.y)])

    # Update display
    pygame.display.flip()
```
<br>

The master function does a dot product check to make sure that triangles are only drawn when they should be, the code would look like this:
<br>

```python
for mesh in myMeshList:

    transformed = TransformTriangles(mesh.tris, mesh.rot, myCamera)

    for r in TranslateTriangles(transformed, mesh.pos, myCamera):
        if VectorDoP(r.normal, Vector(0, 0, 1) >= -0.3):
            translated.append(r)

    projected = ProjectTriangles(translated, myCamera)
        
    for i in projected:
            
        # Draw the projected triangle to the screen, using the Z as our light direction
        pygame.draw.polygon(screen, (max(i.normal.z, 0) * 255, max(i.normal.z, 0) * 255, max(i.normal.z, 0) * 255), [(i.p1.x, i.p1.y), (i.p2.x, i.p2.y), (i.p3.x, i.p3.y)])
```