Table of Contents:
- List Object Functions
    - Triangles
    - Rays
    - Particles
    - Hits
- Vector Functions
- VectorUV Functions
- Triangle Functions
- Matrix Functions
- Mesh Functions
- Thing Functions
- Collisions and Physics Functions
- Train Functions
- Lighting
- Rastering
- Custom Pipeline Functions
- Misc. Functions

<br><br>

### Legend:

Arguments marked with a * are optional

Unless it returns void, functions that change an input (such as VectorAdd) will return a new object without updating the originals.

Quite a few parameters specify the type of variable expected, with a starting letter:
<br>
f for float, v for vector, Capitals mean normalized.

<br>

# List Object Functions
A few objects are still lists, so these are more human-friendly ways to access properties.

<br>

## Triangles

<br>

## TriGetP1(tri)
returns the first point of a triangle.

<br>

## TriGetP2(tri)
returns the second point of a triangle.

<br>

## TriGetP3(tri)
returns the third point of a triangle.

<br>

## TriGetNormal(tri) -> vector
returns the normal of the triangle.

TriGetNormal() will retrieve the stored normal, wheras GetNormal() will calculate a new one.

<br>

## TriSetNormal(tri, vector) -> void
sets the normal of the triangle (set automatically during rasterization)

<br>

## TriGetColour(tri) -> vector
returns the colour of the triangle.

<br>

## TriSetColour(tri, vector) -> void
sets the colour of the triangle

<br>

## TriGetWPos(tri) -> vector
returns the world position of the triangle

<br>

## TriSetWPos(tri, vector) -> void
sets the world position of a triangle

<br>

## TriGetShade(tri) -> vector
returns the baked lighting colour of the triangle

<br>

## TriSetShade(tri, VColour) -> void
sets the baked lighting colour of a triangle

<br>

## TriGetId(tri) -> int
returns the id of the triangle

<br>

## TriSetId(tri, id) -> void
sets the id of a triangle (set automatically during rasterization)

<br>

## Rays

<br>

## RayGetStart(ray) -> vector
returns the start position of a ray

<br>

## RaySetStart(ray, vector) -> void
sets the start position of a ray

<br>

## RayGetEnd(ray) -> vector
returns the end position of a ray

<br>

## RaySetEnd(ray, vector) -> void
sets the end position of a ray

<br>

## RayGetDirection(ray) -> vector
returns the direction of a ray

<br>

## RayGetLength(ray) -> float
returns the length of a ray

<br>

## RayGetIsArrow(ray) -> bool
returns wether or not the ray is an arrow

<br>

## RaySetIsArrow(ray, bIsArrow) -> void
sets wether or not the ray is an arrow

<br>

## Particles

<br>

## PartGetTime(particle) -> float
returns the time left of a particle

<br>

## PartSetTime(particle, float) -> void
sets the time left of a particle. I made a mistake and it says iLayer, but it's a float.

<br>

## PartGetPos(particle) -> vector
returns the position of a particle

<br>

## PartSetPos(particle, vector) -> void
sets the position of a particle

<br>

## PartGetVelocity(particle) -> vector
returns the velocity of a particle

<br>

## PartSetVelocity(particle, vector) -> void
sets the velocity of a particle

<br>

## Hits

<br>

## HitCheck(hit) -> bool
returns wether or not it hit.

and if so...

<br>

## HitGetPos(hit) -> vector
returns the position of the hit

<br>

## HitGetDistance(hit) -> float
returns the distance between the ray start and the hit

<br>

## HitGetNormal(hit) -> vector
returns the normal of the triangle that was hit

<br>

## HitGetTri(hit) -> tri
returns the triangle that was hit

<br><br>

# Vector Functions

<br><br>

## VectorAdd(vector1, vector2) -> vector
returns the sum of the vectors

<br>

## VectorAddF(vector, float) -> vector
returns a vector with the float added to each axis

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

## VectorDiv(vector, vector) -> vector
returns the first vector divided by the second

<br>

## VectorDivF(vector, float) -> vector
returns a vector, divided by the float

<br>

## VectorMod(vector1, vector2) -> vector
returns a vector with each axis modulo'd individually

<br>

## VectorModF(vector, int) -> vector
returns a vector with each axis modulo'd by the int (I meant I instead of F).

<br>

## CrossProduct(vector1, vector2) -> vector
returns the cross product of 2 vectors

<br>

## DotProduct(vector1, vector2) -> vector
returns the dot product of 2 vectors

<br>

## VectorFloor(vector) -> vector
returns a vector with each axis floor()'d

<br>

## VectorABS(vector) -> vector
returns a vector with each axis abs()'d

<br>

## VectorComb(vector) -> float
returns the axis of a vector added together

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
returns whether or not the vectors are equal

<br>

## VectorCompare(vector1, vector2) -> bool
returns whether or not vector1 is greater than vector2, in terms of absolute magnitude

<br>

## VectorNegate(vector) -> vector
returns the negated vector

<br>

## VectorPureDirection(vector) -> vector
returns a vector with the strongest axis being 1, others are 0

<br>

## VectorZero(vector, fThreshold) -> vector
returns a vector where all axis below the fThreshold are 0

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

## ShortestPointToPlane(startPoint, planeNrm, planePos) -> float
returns a float from -1 to 1 indicating which side of the plane the given point lies on.

<br>

## VectorGetLength(vector) -> float
returns the length of a vector

<br>

## VectorNormalize(vector) -> vector
returns the normalized vector

<br>

## VectorMax(v1, v2) -> vector
shortcut for using a max() on each axis individually.

<br>

## VectorMin(v1, v2) -> vector
shortcut for using a min() on each axis individually.

<br>

## VectorMaxF(v, f) -> vector
shortcut for using a max() on each axis.

<br>

## VectorMinF(v, f) -> vector
shortcut for using a min() on each axis.

<br>

## VectorAverage(list_of_vectors) -> vector
returns the average of a given list of vectors.

<br>

## WrapRot(vRot) -> vector
returns a rot with each axis wrapped to 0-359

<br>

## RotTo(vRot, VTarget) -> vector
returns the rotated target direction, used to get anything's up, forward, right, or anything-in-between vector

<br><br>

# VectorUV Functions
The second vector does not have to be a vectorUV. The first vector's normal and UV are carried.

<br><br>

## VectorUVAdd(v1, v2) -> VectorUV
adds the second vector to the first.

<br>

## VectorUVSub(v1, v2) -> VectorUV
subtracts the second vector from the first.

<br>

## VectorUVMul(v1, v2) -> VectorUV
multiplies the first vector by the second.

<br>

## VectorUVMulF(v, f) -> VectorUV
multiplies the vectorUV by a float

<br>

## VectorUVDiv(v1, v2) -> VectorUV
divides the first vector by the second

<br>

## VectorUVDivF(v, f) -> VectorUV
divides the vectorUV by a float

## VectorUVIntersectPlane(pPos, pNrm, lSta, lEnd) -> vectorUV
returns the point where a line intersects a plane, with interpolated UV coordinates

<br>

## VectorUVFloor(vectorUV) -> vectorUV
Shortcut instead of floor()-ing each axis

<br><br>

# Triangle Functions
Most of these return new triangles, does not modify the original

<br><br>

## TriAdd(triangle, vector) -> triangle
Shortcut instead of VectorAdd-ing each point

<br>

## TriSub(triangle, vector) -> triangle
Shortcut instead of VectorSub-ing each point

<br>

## TriMul(triangle, vector) -> triangle
You get the point

<br>

## TriMulF(triangle, float) -> triangle

<br>

## TriDivF(triangle, float) -> triangle

<br>

## GetNormal(triangle) -> vector
Calculates the normal of a triangle.

<br>

## TriAverage(triangle) -> vector
returns the center point of a triangle

<br>

## TriClipAgainstPlane(planePosition, planeNormal, tri)
returns a list of triangles, either containing the original triangle if it's in front of the plane, split up triangles that clip the plane, or no triangles if it's behind the plane.

<br>

## TriClipAgainstZ(tri, camera)
does a TriClipAgainstPlane(), for the camera's near clip plane

<br>

## TriClipAgainstScreenEdges(tri, camera)
does a TriClipAgainstPlane(), for all 4 edges of the screen.

<br>

## TriSortAverage(triangle) -> float
returns the average point's distance from the camera. A key for sorting triangles.

<br>

## TriSortFurthest(triangle) -> float
returns the furthest point from the camera. A key for sorting triangles.

<br>

## TriSortClosest(triangle) -> float
returns the closest point from the camera. A key for sorting triangles.

<br>

## Triangulate(list_of_vectors) -> list of tris
returns a list of tris, given a list of vectors

# Matrix Functions
My version of a matrix is just a list of lists, to set or retrive a value it's myMatrix[x][y]
<br>

## VecMatrixMul(vectorUV, matrix) -> vectorUV
multiplies the vector by the matrix and returns the vectorUV

<br>

## Vec3MatrixMul(vector, matrix) -> vector
returns the vector by the matrix

<br>

## MatrixMatrixMul(matrix1, matrix2) -> matrix
returns the multiplied matrixes

<br>

## TriMatrixMul(triangle, matrix) -> triangle
Shortcut for multiplying a matrix by each point of a triangle

<br>

## PointAtMatrix(pos, target, up) -> matrix
returns a point-at matrix, given a position, target location, and up direction

<br>

## LookAtMatrix(pos, target, up) -> matrix
returns the inverse of the point-at matrix given a position, target location, and up direction.

<br>

## MatrixMakeProjection(fov) -> matrix
returns a projection matrix, given an FOV

<br>

## MatrixMakeRotX(angle) -> matrix
returns an X rotation matrix given an angle value in degrees

<br>

## MatrixMakeRotY(angle) -> matrix
returns an Y rotation matrix given an angle value in degrees

<br>

## MatrixMakeRotZ(angle) -> matrix
returns an Z rotation matrix given an angle value in degrees



<br><br><br>

# Mesh Functions

<br><br><br>

## LoadMesh(filename, *vPos, *VScale) -> mesh
Creates a mesh from an OBJ, DAE, X3D, PLY, or STL file.

<br>

## LoadAniMesh(filename, *vPos, *VScale) -> mesh
Creates an animated mesh from an OBJ sequence or AnimatedOBJ file

<br>

<br><br><br>

# Thing Functions

<br><br><br>

## AddThing(thing, *iLayer) -> void
adds a thing to the specified layer (third layer by default)

<br>

## AddThings(thingList, *iLayer) -> void
adds a list of things to the specified layer (third layer by default)

<br>

## RemoveThing(thing, *iLayer) -> void
removes a thing from the specified layer (third layer by default)

<br>

## GatherThings() -> list
returns a list of all things in all layers.

<br>

## AddDupe(thing, position, rotation, *iLayer) -> dupe
Adds a dupe to the global list in the iLayer, and returns it.
<br>
If iLayer is -1, doesn't add to global list.

<br><br><br>

# Collisions and Physics Functions

<br><br><br>

## GatherCollisions(thingList) -> collisionList
returns a list of things that are colliding

<br>

## BasicHandleCollisions(collision) -> void
takes the list from GatherCollisions() and sets the position of things to try and separate them.

<br>

## HandlePhysicsFloor(thingList, *floorHeight) -> void
sets the position of things based on their physics calculations. Gravity is included, so there's a floor that things won't fall past. (0 unless specified.)

<br>

## HandlePhysicsTrain(thingList, train) -> void
same as HandlePhysicsFloor() except uses a train to determine height.

<br>

## PhysicsCollisions(thingList) -> void
will GatherCollisions(), then applies velocity to separate any collisions. Will only push objects that have a physics body.

<br><br><br>

# Train Functions

<br><br><br>

## BakeTrain(train, *iPasses, *FStrength, *fAmplitude) -> void
Blurs the terrain into smooth hills and creates a mesh out of the points, stored in z3dpy.trainMesh

<br>

## TrainInterpolate(train, x, y) -> float
returns the height at a certain location, interpolating between values.

<br><br><br>

# Lighting

<br><br><br>

## CheapLighting(tri, *drawRay) -> float
returns the shade of a triangle, using cheap direction based lighting. optionally you can specify whether or not to add to the global rays list for drawing. (False by default)

<br>

## ExpensiveLighting(tri) -> float
returns the shade of a triangle, using an expensive technique that checks for shadows.

<br>

## BakeLighting(thingList, *bExpensive, *lightList, *shadowcasterList) -> void
saves the lighting calculations to each triangle's shade variable. optional parameter to specify expensive lighting. Shadowcasters is the list of Things to check for collisions.

<br><br><br>

# Rastering

<br><br><br>

## TriToLines(tri, draw) -> void
converts a triangle to lines, and gives them to the draw function as they are calculated.

<br>

## TriToPixels(tri, draw) -> void
converts a triangle to pixels, and gives them to the draw function as they are calculated.

<br>

## TriToTexels(tri, draw) -> void
converts a triangle to pixels with Affine-mapped UVs, and gives them to the draw function as they are calculated.

<br><br><br>

# Custom Render Pipeline Functions

<br><br>

<br>

## TransformTris(triangleList, pos, target, up, *scale, *bCull, *material) -> triangle list
Turns local triangles into world triangles, executing the material's shaders before and after.

<br>

## WTransformTris(triangleList, rot) -> triangle list
The old method of transforming triangles, with a rotation matrix. (needs a TranslateTris() afterwards)

<br>

## TranslateTris(triangleList, pos) -> triangle list
WTransformTris() only does rotation, so TranslateTris() is needed afterwards

<br>

## ViewTris(triangleList) -> triangle list
Turns world triangles into view triangles

<br>

## ProjectTris(triangleList) -> triangle list
Turns view triangles into screen-space triangles.

<br>

<br><br><br>

# Misc. Functions

<br><br><br>

## RGBToHex(vColour) -> string
returns the hex form of a colour, prefixed with a '#'

<br>

## ListInterpolate(list, fIndex) -> float
interpolates between numbers in a list based on fIndex

<br>

## ListExclude(list, index) -> list
returns the list, with the index removed, for temporary exclusion, or for replacing the list as a solution to remove()

<br>

## ListNDFlatten(list_of_lists) -> list
flattens an N-dimensional list.

<br>

## StringSweepUntil(string, start, symbols, *step) -> int
It's like find but with multiple options, sweeps through the string until any of the characters in the symbols string are encountered.

<br>

## Sign(float) -> 1, 0, or -1
returns the sign of the input, positive, negative, or 0

<br>

## TripleEquals(a, b) -> bool
returns if a and b are pointing at the same object, does not compare value. This might not work depending on the interpreter.