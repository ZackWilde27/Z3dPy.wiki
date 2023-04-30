## z3dpy.Vector(x, y, z)
Standard 3 point vector, could also be used as RGB
### Components: x, y, z
<br>

## z3dpy.Vector4(x, y, z, w)
Vector with a W component for matrix math. I didn't end up using it but you might.
### Components: x, y, z, w
<br>

## z3dpy.Triangle(point1, point2, point3)
A triangle is made up of 3 vectors
### Components: p1, p2, p3, lighting, normal
<br>

## z3dpy.Mesh(triangles, x, y, z)
A mesh is composed of a list of triangles, and has it's own x, y, and z
### Components: tris, pos, rot, colour, id, SetColour(c), SetId(id)
SetColour() takes a vector and sets the colour accordingly. DrawTriangleS() will shade using this colour.
<br>

SetId() will cause all projected triangles from this mesh to share the id, so you know when a triangle came from a specific mesh

<br>

## z3dpy.Camera(x, y, z, width, height, fov, nearClip, farClip)
Camera object for defining information about the scene.
### Components: x, y, z, roll, pitch, yaw, target, forward, up, fov, scrH, scrW, nc, fc, GetVector()
GetVector() returns the x y and z as a vector