# Zack's Python Rasterizer Wiki

# Classes

### Vector(x, y, z)
Standard 3 point vector, could also be used as RGB

### Triangle(point1, point2, point3)
A triangle is made up of 3 vectors

### Mesh(triangles, x, y, z)
A mesh is composed of a list of triangles, and has it's own x, y, and z

### Camera(x, y, z, width, height, fov, nearClip, farClip)
Camera object for defining information about the scene.

# Functions

### RasterTriangles(meshList, camera) -> list
returns a list of triangles to draw to the screen. Ignore the z and just draw the x and y points.

## Vector Functions

### VectorAdd(vector1, vector2) -> vector
returns the sum of the vectors

### VectorSub(vector1, vector2) -> vector
returns the first vector subtract by the second vector

### VectorMul(vector1, vector2) -> vector
returns the first vector multiplied by the second

### VectorMulF(vector, float) -> vector
returns the vector multiplied by the float

### VectorDiv(vector1, vector2) -> vector
returns the first vector divided by the second

### VectorDivF(vector, float) -> vector
returns the vector, divided by the float

### VectorCrP(vector1, vector2) -> vector
returns the cross product of 2 vectors

### VectorDoP(vector1, vector2) -> vector
returns the dot product of 2 vectors

### VectorGetLength(vector) -> float
returns the length of a vector

### VectorToList(vector) -> list
returns the vector as a list

### VectorNormalize(vector) -> vector
returns the normalized vector

## Triangle Functions

### TriangleAdd(triangle, vector) -> triangle
Shortcut instead of VectorAdd-ing each point

### GetNormal(triangle) -> vector
returns the normal vector of a given triangle

### DrawTriangleRGB(triangle, surface, colour, pygame) -> void
Shortcut for drawing a triangle to a pygame screen, with the colour given as a vector

### DrawTriangleF(triangle, surface, float, pygame) -> void
Same shortcut, except instead of colour, brightness as a float (0-1)

## Matrix Functions

### GetTranslationMatrix(x, y, z) -> numpy.matrix
returns a translation matrix given a camera x, y, and z

### MatrixMul(vector, matrix) -> vector
returns the vector multiplied by the matrix, using NumPy.

### MatrixMult(vector, matrix) -> vector
returns the vector multiplied by the matrix, using my own matrix multiplier

### TriMatrixMul(triangle, matrix) -> triangle
Shortcut for multiplying a matrix by each point of a triangle (uses the NumPy method)

### PointAtMatrix(position, target, up) -> numpy.matrix
returns a rotation matrix given a start position, target direction, and up direction

### LookAtMatrix(position, target, up) -> numpy.matrix
returns a rotation matrix given a start position, target direction, and up direction

### MatrixMakeRotX(angle) -> numpy.matrix
returns an X rotation matrix given an angle value

## Misc Functions

### LoadMesh(filename, x, y, z) -> mesh
returns a mesh, using the filename







