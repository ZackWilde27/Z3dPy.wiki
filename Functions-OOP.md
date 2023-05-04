# OOP Functions

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Functions">Docs for function version can be found here</a>
<br>

# Raster Functions
<br>

## RasterThings(thingList, camera) -> triangle list
returns a list of triangles to draw to the screen, given a list of things, and a camera to render from.

<br>

## RasterMeshList(meshList, camera) -> triangle list
returns a list of triangles to draw to the screen, given a list of meshes, and a camera to render from.

<br>

## RasterTriangles(meshList, camera) -> triangle list
Backwards compatibility, so it's the same as RasterMeshList()

<br>



<br>

## RasterThing(thing, camera) -> triangle list
returns a list of triangles to draw to the screen, given a thing, and a camera to render from.

<br>

## RasterMesh(mesh, camera) -> triangle list
returns a list of triangles to draw on the screen, given a mesh, and a camera to render from.

<br>

<br>

<br>

**If you are using PyGame, here are some convenient functions for drawing triangles**

<br>

## DrawTriangleS(triangle, surface, float, pygame) -> void
Draws a flat shaded triangle, using the originating mesh's colour.

<br>

## DrawTriangleF(triangle, surface, float, pygame) -> void
Draws a flat shaded triangle, simple grayscale.

<br>

## DrawTriangleRGB(triangle, surface, colour, pygame) -> void
Draws a triangle with the colour supplied.

<br>

<br>

If you aren't using PyGame, ignore the z and just draw the x and y points.

<br>

<br>

# Custom Render Pipeline Functions

The above functions do pretty much everything in one function. Does all the matrix math for camera positioning and object rotation, projects them to the camera coordinates, and sorts based on depth. But what if you want more control?

<br>

## SetInternalCamera(camera) -> void
sets the internal camera, and computes a bunch of constants needed for rendering. Do this before everything else

<br>

## TransformTriangles(triangleList, rotation) -> triangle list
returns a list of rotated triangles. given a list of triangles, the new rotation, and camera object.

<br>

## TranslateTriangles(triangleList, position) -> triangle list
returns a list of translated triangles, given a list of triangles, the new position, and camera object.

<br>

## ViewTriangles(triangleList) -> triangle list
returns the list of viewed triangles, given a list of triangles, and camera object.

<br>

## ProjectTriangles(triangleList) -> triangle list
returns the list of projected triangles, given a list of triangles, and camera object.

<br>

**These functions should be done in order, so first Transform, then Translate, then View, then Project.**

<br>

# Vector Functions

<br>

## VectorAdd(vector1, vector2) -> vector
returns the sum of the vectors

<br>

## VectorSub(vector1, vector2) -> vector
returns the first vector subtracted by the second vector

<br>

## VectorMul(vector1, vector2) -> vector
returns the first vector multiplied by the second

<br>

## VectorMulF(vector, float) -> vector
returns the vector multiplied by the float

<br>

## VectorDivF(vector, float) -> vector
returns the vector, divided by the float

<br>

## VectorCrP(vector1, vector2) -> vector
returns the cross product of 2 vectors

<br>

## VectorDoP(vector1, vector2) -> vector
returns the dot product of 2 vectors

<br>

## VectorRotateX(vector, degrees) -> vector
returns the vector rotated around the x axis

<br>

## VectorRotateY(vector, degrees) -> vector
returns the vector rotated around the y axis

<br>

## VectorRotateZ(vector, degrees) -> vector
returns the vector rotated around the z axis

<br>

## VectorEqual(vector1, vector2) -> bool
returns true if the vectors are equal

<br>

## DistanceBetweenVectors(vector1, vector2) -> float
returns the distance between the two vectors

<br>

## DirectionBetweenVectors(vector1, vector2) -> vector
returns the direction from the first vector towards the second

<br>

## VectorIntersectPlane(planePos, planeNrm, lineStart, lineEnd) -> vector
returns the point where a line intersects a plane

<br>

## ShortestPointToPlane(startPoint, planeNrm, planePos) -> vector
returns the closest point on the plane to the startPoint

<br>

## VectorGetLength(vector) -> float
returns the length of a vector

<br>

## VectorToList(vector) -> vector list
returns the vector as a list

<br>

## VectorNormalize(vector) -> vector
returns the normalized vector

<br>

# Triangle Functions
<br>

## TriangleAdd(triangle, vector) -> triangle
Shortcut instead of VectorAdd-ing each point

<br>

## TriangleSub(triangle, vector) -> triangle
Shortcut instead of VectorSub-ing each point

<br>

## TriangleMul(triangle, vector) -> triangle
You probably get the point

<br>

## TriangleMulF(triangle, float) -> triangle

<br>

## TriangleDivF(triangle, float) -> triangle

<br>

## GetNormal(triangle) -> vector
returns the normal vector of a given triangle

<br>

## TriangleAverage(triangle) -> vector
returns the center point of the triangle

<br>

## triSort(triangle) -> float
returns the inverse of the distance from the camera, after averaging each point of the triangle. Used when sorting triangles but you might have some other use for it

<br>

# Matrix Functions
My version of a matrix is just a list of lists, so to set or retrive a value it's myMatrix[x][y]
<br>

## GetTranslationMatrix(x, y, z) -> matrix
returns a translation matrix given a camera x, y, and z

<br>

## MatrixMul(vector, matrix) -> vector4
multiplies the vector by the matrix and returns the vector4

<br>

## TriMatrixMul(triangle, matrix) -> triangle
Shortcut for multiplying a matrix by each point of a triangle

<br>

## PointAtMatrix(position, target, up) -> matrix
returns a rotation matrix given a start position, target direction, and up direction

<br>

## MatrixMakeRotX(angle) -> matrix
returns an X rotation matrix given an angle value in degrees

<br>

## MatrixMakeRotY(angle) -> matrix
returns an Y rotation matrix given an angle value in degrees

<br>

## MatrixMakeRotZ(angle) -> matrix
returns an Z rotation matrix given an angle value in degrees


<br>

# Mesh Functions
<br>

## LoadMesh(filename, x, y, z) -> mesh
returns a mesh, using the filename, with a scale of 1

<br>

## LoadMeshScl(filename, x, y, z, sclX, sclY, sclZ) -> mesh
returns a mesh, using the filename, with custom scale

<br>

## NewCube(scale, x, y, z) -> mesh
returns a basic cube mesh, used for debugging