<br>

# Main Functions
<br>

## RasterMesh(mesh, camera) -> triangle list
returns a list of triangles to draw to the screen, given a mesh, and camera object

## RasterMeshList(meshList, camera) -> triangle list
returns a list of triangles to draw to the screen, given a list of meshes, and a camera object.

## RasterTriangles(meshList, camera) -> triangle list
Backwards compatibility, so it's the same as RasterMeshList()

<br>
<br>

Ignore the z and just draw the x and y points.

These ones do pretty much everything in one function. Does all the matrix math for camera positioning and object rotation, projects them to the camera coordinates, and sorts based on depth. But what if you want more control?

## TransformTriangles(triangleList, rotation, camera) -> triangle list
returns a list of rotated triangles. given a list of triangles, the new rotation, and camera object.

## TranslateTriangles(triangleList, position, camera) -> triangle list
returns a list of translated triangles, given a list of triangles, the new position, and camera object.

## ViewTriangles(triangleList, camera) -> triangle list
returns the list of viewed triangles, given a list of triangles, and camera object.

## ProjectTriangles(triangleList, camera) -> triangle list
returns the list of projected triangles, given a list of triangles, and camera object.

<br>

These functions should be done in order, so first Transform, then Translate, then View, then Project.

<br>

# Vector Functions
<br>

## VectorAdd(vector1, vector2) -> vector
returns the sum of the vectors

## VectorSub(vector1, vector2) -> vector
returns the first vector subtracted by the second vector

## VectorMul(vector1, vector2) -> vector
returns the first vector multiplied by the second

## VectorMulF(vector, float) -> vector
returns the vector multiplied by the float

## VectorDivF(vector, float) -> vector
returns the vector, divided by the float

## VectorCrP(vector1, vector2) -> vector
returns the cross product of 2 vectors

## VectorDoP(vector1, vector2) -> vector
returns the dot product of 2 vectors

## VectorGetLength(vector) -> float
returns the length of a vector

## VectorToList(vector) -> vector list
returns the vector as a list

## VectorNormalize(vector) -> vector
returns the normalized vector

<br>

# Triangle Functions
<br>

## TriangleAdd(triangle, vector) -> triangle
Shortcut instead of VectorAdd-ing each point

## TriangleSub(triangle, vector) -> triangle
Shortcut instead of VectorSub-ing each point

## TriangleMul(triangle, vector) -> triangle
You probably get the point

## TriangleMulF(triangle, float) -> triangle

## TriangleDivF(triangle, float) -> triangle

## GetNormal(triangle) -> vector
returns the normal vector of a given triangle

## triSort(triangle) -> float
returns the inverse of the distance from the camera, after averaging each point of the triangle. Used when sorting triangles but you might have some other use for it

## DrawTriangleRGB(triangle, surface, colour, pygame) -> void
Shortcut for drawing a triangle to a pygame screen, with the colour given as a vector

## DrawTriangleF(triangle, surface, float, pygame) -> void
Same shortcut, except instead of colour, brightness as a float (0-1)

<br>

# Matrix Functions
My version of a matrix is just a list of lists, so to set or retrive a value it's myMatrix[x][y]
<br>

## GetTranslationMatrix(x, y, z) -> matrix
returns a translation matrix given a camera x, y, and z

## MatrixMul(vector, matrix) -> vector4
multiplies the vector by the matrix and returns the vector4

## TriMatrixMul(triangle, matrix) -> triangle
Shortcut for multiplying a matrix by each point of a triangle

## PointAtMatrix(position, target, up) -> matrix
returns a rotation matrix given a start position, target direction, and up direction

## MatrixMakeRotX(angle) -> matrix
returns an X rotation matrix given an angle value in degrees

## MatrixMakeRotY(angle) -> matrix
returns an Y rotation matrix given an angle value in degrees

## MatrixMakeRotZ(angle) -> matrix
returns an Z rotation matrix given an angle value in degrees


<br>

# Mesh Functions
<br>

## LoadMesh(filename, x, y, z) -> mesh
returns a mesh, using the filename

## NewCube(scale, x, y, z) -> mesh
returns a basic cube mesh, used for debugging
