Table of Contents:
- Object Functions
    - Triangles
    - Meshes
    - AnimMeshes
    - Things
    - Lights
    - Rays
    - Trains
    - Cameras
- Vector Functions
- VectorUV Functions
- Triangle Functions
- Matrix Functions
- Mesh Functions
- Collisions and Physics Functions
- Train Functions
- Raster Functions
- Drawing and Shader Functions
    - PyGame
    - Tkinter
    - Lighting
    - "Rastering"
- Custom Pipeline Functions

<br><br>

### Legend:

Arguments marked with a * are optional

Functions that modify will return a new object, without changing the originals. such as VectorAdd(), and TriAdd()

<br>

# Object Functions
These functions are for setting and accessing variables inside "objects"

<br>

## Triangles

<br>

## TriGetNormal(tri) -> vector
returns the normal of the triangle.

TriGetNormal() will retrieve the normal, wheras GetNormal() will calculate a new one.

<br>

## TriSetNormal(tri, vector) -> void
sets the normal of the triangle (set automatically during rasterization)

<br>

## TriGetColour(tri) -> vector
returns the colour of the triangle.

<br>

## TriSetColour(tri, vector) -> void
sets the colour of the triangle (set automatically during rasterization)

<br>

## TriGetWPos(tri) -> vector
returns the world position of the triangle

<br>

## TriSetWPos(tri, vector) -> void
sets the world position of a triangle (set automatically during rasterization)

<br>

## TriGetShade(tri) -> float
returns the baked shade of the triangle

<br>

## TriSetShade(tri, FShade) -> void
sets the baked shade of a triangle, from 0-1

<br>

## TriGetId(tri) -> int
returns the id of the triangle

<br>

## TriSetId(tri, id) -> void
sets the id of a triangle (set automatically during rasterization)

<br>

## Meshes

<br>

## MeshSetTris(mesh, tris) -> void
Sets the tris of the given mesh

<br>

## MeshGetTris(mesh)
returns the mesh's list of triangles

<br>

## MeshSetPos(mesh, vector) -> void
Sets the position of the given mesh

<br>

## MeshGetPos(mesh) -> vector
returns the position of the given mesh

<br>

## MeshSetRot(mesh, vector) -> void
Sets the rotation of the mesh

<br>

## MeshAddRot(mesh, vector) -> void
Adds rotation to the mesh by the x, y, and z separately

<br>

## MeshSubRot(mesh, vector) -> void
Subtracts the rotation of the mesh by the x, y, and z separately

<br>

## MeshMulRot(mesh, vector) -> void
Multiplies the rotation of the mesh by the x, y, and z separately

<br>

## MeshDivRot(mesh, vector) -> void
Divides mesh rotation by the x, y and z separately

<br>

## MeshGetRot(mesh) -> vector
returns the rotation of the mesh

<br>

## MeshSetColour(mesh, vector) -> void
sets the colour of the mesh

<br>

## MeshGetColour(mesh) -> vector
returns the colour of the mesh

<br>

## MeshSetId(mesh, id) -> void
sets the id of the mesh

<br>

## MeshGetId(mesh) -> int
returns the id of the mesh

<br>

## AnimMeshes

<br>

## AnimMeshGetFrame(animMesh) -> int
returns the frame counter, the current frame being played

<br>

## AnimMeshSetFrame(animMesh, iFrame) -> void
sets the frame counter

<br>

## AnimMeshIncFrame(animMesh) -> void
increments the frame counter

<br>

## AnimMeshDecFrame(animMesh) -> void
decrements the frame counter

<br>

## AnimMeshSetFrameFunc(animMesh, iFrame, function) -> void
sets the function to be run on iFrame of animation

<br>

## AnimMeshSetFrameNext(animMesh, iFrame, iNext) -> void
sets the frame that is played after iFrame

used to create looping animations

<br>

## Things

<br>

## AddThing(thing *iLayer) -> void
adds a thing to the internal list, defaulting to the third layer

<br>

## RemoveThing(thing *iLayer) -> void
removes a thing from the internal list, defaulting to the third layer

<br>

## ThingSetPos(thing, vector) -> void
sets the position of a thing

<br>

## ThingSetPosX(thing, x) -> void
sets the x position of a thing

<br>

## ThingSetPosY(thing, y) -> void
sets the y position of a thing

<br>

## ThingSetPosZ(thing, z) -> void
sets the z position of a thing

<br>

## ThingAddPosX(thing, x) -> void
adds to the x position of a thing

<br>

## ThingAddPosY(thing, y) -> void
adds to the y position of a thing

<br>

## ThingAddPosZ(thing, z) -> void
adds to the z position of a thing

<br>

## ThingGetPos(thing) -> vector
returns the position of the mesh

<br>

## ThingGetPosX(thing) -> float
returns the x position of a thing

<br>

## ThingGetPosY(thing) -> float
returns the y position of a thing

<br>

## ThingGetPosZ(thing) -> float
returns the z position of a thing

<br>

## ThingSetRot(thing, vector) -> void
sets the rotation of a thing

<br>

## ThingAddRot(thing, vector) -> void
adds rotation to a thing

<br>

## ThingSubRot(thing, vector) -> void
subtracts rotation from a thing

<br>

## ThingMulRot(thing, vector) -> void
multiplies a thing's rotation by a vector

<br>

## ThingDivRot(thing, vector) -> void
divides a thing's rotation by a vector

<br>

## ThingSetPitch(thing, deg) -> void
sets the pitch of a thing

<br>

## ThingSetRoll(thing, deg) -> void
sets the roll of a thing

<br>

## ThingSetYaw(thing, deg) -> void
sets the yaw of a thing

<br>

## ThingGetRot(thing) -> vector
returns the rotation of a thing

<br>

## ThingGetPitch(thing) -> float
returns the pitch of a thing

<br>

## ThingGetRoll(thing) -> float
returns the roll of a thing

<br>

## ThingGetYaw(thing) -> float
returns the yaw of a thing

<br>

## ThingSetId(thing, id) -> void
sets the id of a thing

<br>

## ThingGetId(thing) -> int
returns the id of a thing

<br>

## ThingIncFrames(thing) -> void
increments the frame counter of all animMeshes in a thing

<br>

## ThingSetupHitbox(thing, *type, *id, *radius, *height)
gives the thing a hitbox

<br>

## ThingSetCollision(thing, type, id, radius, height)
changes the collision data of a thing and replaces the hitbox mesh.

<br>

## ThingGetHitboxMesh(thing) -> mesh
returns the hitbox mesh of a thing

<br>

## ThingGetHitboxHeight(thing) -> float
returns the height of a thing's hitbox

<br>

## ThingGetHitboxRadius(thing) -> float
returns the hitbox radius of a thing

<br>

## ThingGetHitboxId(thing) -> int
returns the collision id of a thing

<br>

## ThingGetHitboxType(thing) -> int
returns the type of hitbox (0 = sphere, 1 = cylinder, 2 = cube)

<br>

## ThingSetupPhysics(thing) -> void
gives the thing a physics body

<br>

## ThingGetPhysics(thing) -> PhysicsBody
returns the physics body of a thing

<br>

## ThingGetVelocity(thing, vector) -> void
sets the velocity of a thing

<br>

## ThingSetVelocityX(thing, x) -> void
sets the x velocity of a thing

<br>

## ThingSetVelocityY(thing, y) -> void
sets the y velocity of a thing

<br>

## ThingSetVelocityZ(thing, z) -> void
sets the z velocity of a thing

<br>

## ThingGetVelocity(thing) -> vector
returns the velocity of a thing

<br>

## ThingGetVelocityX(thing) -> float
returns the x velocity of a thing

<br>

## ThingGetVelocityY(thing) -> float
returns the y velocity of a thing

<br>

## ThingGetVelocityZ(thing) -> float
returns the z velocity of a thing

<br>

## ThingAddVelocity(thing, vector) -> void
adds velocity to a thing

<br>

## ThingSubVelocity(thing, vector) -> void
subtracts velocity from a thing

<br>

## ThingSetAcceleration(thing, vector) -> void
sets the acceleration of a thing

<br>

## ThingGetAcceleration(thing) -> vector
returns the acceleration of a thing

<br>

## ThingSetMass(thing, mass) -> void
sets the mass of a thing

<br>

## ThingGetMass(thing) -> float
returns the mass of a thing

<br>

## ThingSetFriction(thing, frc) -> void
sets the friction of a thing

<br>

## ThingGetFriction(thing) -> float
returns the friction of a thing

<br>

## ThingSetBounciness(thing, bnc) -> void
sets the bounciness of a thing

<br>

## ThingGetBounciness(thing) -> float
returns the bounciness of a thing

<br>

## ThingStop(thing) -> void
sets velocity and acceleration of a thing to 0

<br>

## Lights

<br>

## LightGetPos(light) -> vector
returns the position of a light

<br>

## LightSetPos(light, vector) -> void
sets the position of a light

<br>

## LightSetPosX(light, x) -> void
sets the x position of a light

<br>

## LightSetPosY(light, y) -> void
sets the y position of a light

<br>

## LightSetPosZ(light, z) -> void
sets the z position of a light

<br>

## LightGetStrength(light) -> float
returns the strength of a light

<br>

## LightSetStrength(light, f) -> void
sets the strength of a light (0 - 1)

<br>

## LightGetRadius(light) -> float
returns the radius of a light

<br>

## LightSetRadius(light, f) -> void
sets the radius of a thing

<br>

## LightSetUserVar(light, any) -> void
sets the user variable of a light

<br>

## LightGetUserVar(light) -> any
returns the user variable of a light

<br>

## Rays

<br>

## RayGetStart(ray) -> vector
returns the start position of a ray

<br>

## RaySetStart(ray, vector) -> void
sets the start position of a ray

<br>

## RayGetDirection(ray) -> vector
returns the direction of a ray

<br>

## RayGetEnd(ray) -> vector
returns the end position of a ray

<br>

## RaySetEnd(ray, vector) -> void
sets the end position of a ray

<br>

## RayGetLength(ray) -> float
returns the length of a ray

<br>

## Cameras

<br>

## CameraSetPos(cam, vector) -> void
sets the position of a camera

<br>

## CameraSetPosX(cam, x) -> void
sets the x position of a camera

<br>

## CameraSetPosY(cam, y) -> void
sets the y position of a camera

<br>

## CameraSetPosZ(cam, z) -> void
sets the z position of a camera

<br>

## CameraAddPos(cam, vector) -> void
adds the vector to the camera's position

<br>

## CameraSubPos(cam, vector) -> void
subtracts position from the camera

<br>

## CameraMulPos(cam, vector) -> void
multiplies the camera's position by a vector

<br>

## CameraDivPos(cam, vector) -> void
divides the camera's position by a vector

<br>

## CameraDivPosF(cam, f) -> void
divides the camera's position by a float

<br>

## CameraGetPos(cam) -> vector
returns the position of a camera

<br>

## CameraGetPosX(camera) -> float
returns the x position of a camera

<br>

## CameraGetPosY(camera) -> float
returns the y position of a camera

<br>

## CameraGetPosZ(camera) -> float
returns the z position of a camera

<br>

## CameraGetPitch(cam) -> float
returns the pitch of a camera

<br>

## CameraGetRoll(cam) -> float
returns the roll of a camera

<br>

## CameraGetYaw(cam) -> float
returns the yaw of a camera

<br>

## CameraSetPitch(cam, deg) -> void
sets the pitch of a camera

<br>

## CameraSetRoll(cam, deg) -> void
sets the roll of a camera

<br>

## CameraSetYaw(cam, deg) -> void
sets the yaw of a camera

<br>

## CameraSetRot(cam, vector) -> void
sets the rotation of a camera

<br>

## CameraAddRot(cam, vector) -> void
adds rotation to a camera

<br>

## CameraSubRot(cam, vector) -> void
subtracts rotation from a camera

<br>

## CameraMulRot(cam, vector) -> void
multiplies the rotation of a camera by a vector

<br>

## CameraDivRot(cam, vector) -> void
divides the rotation of a camera by a vector

<br>

## CameraDivRotF(cam, f) -> void
divides the rotation of a camera by a float

<br>

## CameraGetRot(cam) -> vector
returns the rotation of a camera

<br>

## CameraGetScH(cam) -> int
returns the screen height of the camera

<br>

## CameraGetScW(cam) -> int
returns the screen width of the camera

<br>

## CameraSetNCl(cam, f) -> void
sets the near clip of a camera

<br>

## CameraGetNCl(cam) -> float
returns the near clip of a camera

<br>

## CameraSetFCl(cam, f) -> void
sets the far clip of a camera

<br>

## CameraGetFCl(cam) -> float
returns the far clip of a camera

<br>

## CameraSetTargetLocation(cam, vector) -> void
sets the location a camera will look at

<br>

## CameraSetTargetVector(cam, vector) -> void
sets the direction a camera will look

<br>

## CameraSetTargetFP(cam) -> void
uses the camera's rotation to determine target direction, for an easy first person camera.

<br>

## CameraGetTargetLocation(cam) -> vector
returns the location a camera is looking at.

<br>

## CameraGetTargetVector(cam) -> vector
returns the direction a camera is looking

<br>

## CameraGetRightVector(cam) -> vector
returns the direction to the right of the camera.

<br>

## CameraSetUserVar(camera, any) -> void
sets the user variable of a camera

<br>

## CameraGetUserVar(camera) -> any
returns the user variable

<br><br>

# Vector Functions
Almost all of these return new vectors, does not modify the original

<br><br>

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

## VectorDiv(vector, vector) -> vector
returns the first vector divided by the second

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

## VectorFloor(vector) -> vector
returns the vector with each axis math.floor()'d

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
returns true if the vectors are equal

<br>

## VectorCompare(vector1, vector2) -> bool
returns wether or not vector1 is greater than vector2

<br>

## VectorNegate(vector) -> vector
returns the negated vector

<br>

## VectorPureDirection(vector) -> vector
returns a vector with the strongest axis being 1, others are 0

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

## VectorNormalize(vector) -> vector
returns the normalized vector

<br>

## VectorMax(v1, v2) -> vector
returns the vector with the greatest absolute magnitude

<br>

## VectorMin(v1, v2) -> vector
returns the vector with the least absolute magnitute

<br>

## VectorMaxF(v, f) -> vector
shortcut for using a max() on each axis.

<br>

## VectorMinF(v, f) -> vector
shortcut for using a min() on each axis.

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

<br><br>

# Triangle Functions
Most of these return new triangles, does not modify the original

<br><br>

## TriangleAdd(triangle, vector) -> triangle
Shortcut instead of VectorAdd-ing each point

<br>

## TriangleSub(triangle, vector) -> triangle
Shortcut instead of VectorSub-ing each point

<br>

## TriangleMul(triangle, vector) -> triangle
You get the point

<br>

## TriangleMulF(triangle, float) -> triangle

<br>

## TriangleDivF(triangle, float) -> triangle

<br>

## GetNormal(triangle) -> vector
Calculates the normal of a triangle. (TriangleGetNormal() will return the currently stored normal)

<br>

## TriangleAverage(triangle) -> vector
returns the center point of the triangle

<br>

## TriangleClipAgainstPlane(planePosition, planeNormal, tri)
returns a list of triangles, either containing the original triangle if it's in front of the plane, split up triangles that clip the plane, or no triangles if it's behind the plane.

<br>

## TriangleClipAgainstZ(tri, camera)
does a TriangleClipAgainstPlane(), for the camera's near clip plane

<br>

## TriangleClipAgainstScreenEdges(tri, camera)
does a TriangleClipAgainstPlane(), for all 4 edges of the screen.

<br>

## triSortAverage(triangle) -> float
returns the average point's distance from the camera. Used when sorting triangles

<br>

## triSortFurthest(triangle) -> float
returns the furthest point from the camera. Used when sorting triangles.

<br>

# Matrix Functions
My version of a matrix is just a list of lists, so to set or retrive a value it's myMatrix[x][y]
<br>

## VecMatrixMul(vectorUV, matrix) -> vectorUV
multiplies the vector by the matrix and returns the vectorUV

<br>

## Vec3MatrixMul(vector, matrix) -> vector4
multiplies the vector by the matrix and returns the vector4

<br>

## MatrixMatrixMul(matrix1, matrix2) -> matrix
returns the multiplied matrixes

<br>

## TriMatrixMul(triangle, matrix) -> triangle
Shortcut for multiplying a matrix by each point of a triangle

<br>

## PointAtMatrix(pos, target, up) -> matrix
returns a point at matrix, given a position, target location, and up direction

<br>

## LookAtMatrix(camera) -> matrix
returns a look at matrix given a camera. used during the ViewTriangles() stage of rastering

<br>

## MatrixMakeRotX(angle) -> matrix
returns an X rotation matrix given an angle value in degrees

<br>

## MatrixMakeRotY(angle) -> matrix
returns an Y rotation matrix given an angle value in degrees

<br>

## MatrixMakeRotZ(angle) -> matrix
returns an Z rotation matrix given an angle value in degrees

## MatrixMakeProjection(camera) -> matrix
returns the projection matrix, given a camera. Not used

<br><br>

# Mesh Functions

<br><br>

## MeshRotateX(mesh, deg) -> void
rotates all the meshes triangles in the x axis

<br>

## MeshRotateY(mesh, deg) -> void
rotates all the meshes triangles in the y axis

<br>

## MeshRotateZ(mesh, deg) -> void
rotates all the meshes triangles in the z axis

<br>

## LoadMesh(filename, x, y, z, *sclX, *sclY, *sclZ) -> mesh
returns a mesh, using the filename, with a scale of 1

<br>

## NewCube(*x, *y, *z) -> mesh
returns the built-in cube mesh

<br>

## NewSphere(*x, *y, *z) -> mesh
returns the built-in sphere mesh

<br>

## NewCylinder(*x, *y, *z) -> mesh
returns the built-in cylinder mesh

<br>

## NewSusanne(*x, *y, *z) -> mesh
returns the built-in susanne mesh

<br>

## NewZ3dPy(*x, *y, *z) -> mesh
returns the built-in z3dpy mesh

<br><br>

# Collisions and Physics Functions

<br><br>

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

<br><br>

# Train Functions

<br><br>

## BakeTrain(train, *iPasses, *FStrength, *fAmplitude) -> void
blurs terrain into smooth hills. overwrites the original.

<br><br>

# Raster Functions

<br><br>

## SetInternalCamera(camera) -> void
computes the view matrix for the ViewTriangles stage of rendering. This needs to be done when the camera moves or otherwise changes.

<br>

## RasterMeshList(meshList, *sortingMethod, *reverseSort) -> triangle list
returns a list of triangles to draw to the screen, given a list of meshes, and a camera to render from.

sorting method has 3 options: triSortAverage, triSortFurthest, and triSortClosest.

reverseSort is wether or not to reverse sorting. Should be True, except when using the PgPixelShader

<br>

## RasterThings(thingList, *sortingMethod, *reverseSort) -> triangle list
returns a list of triangles to draw to the screen, given a list of things, and a camera to render from.

<br>

## Raster(*sortingMethod, *reverseSort) -> triangle list
same thing as RasterThings() but uses the internal list

<br>

## DebugRaster(*train, *sortingMethod, *reverseSort) -> triangle list
returns a list of triangles to draw to the screen, including hitboxes, lights, rays, and other debug things.

<br>

## CRaster(*sortingMethod, *reverseSort) -> triangle list
returns a list of triangles to draw to the screen, rendered with the C++ extension

<br>

## CRasterThings(*sortingMethod, *reverseSort) -> triangle list
same as RasterThings(), but using the C++ extension

<br>

<br><br>

# Drawing and Shader Functions

<br><br>

## PyGame

<br>

## PgDrawTriFL(tri, surface, pygame) -> void
draws a triangle to a PyGame surface, with dynamic flat lighting

<br>

## PgDrawTriFLB(tri, surface, pygame) -> void
draws a triangle to a PyGame surface, with baked flat lighting.

<br>

## PgDrawTriRGB(tri, vector, surface, pygame) -> void
draws a triangle to a PyGame surface. it's a vector so xyz is rgb

<br>

## PgDrawTriRGBF(tri, vector, surface, pygame) -> void
draws a triangle to a PyGame surface. converts 0-1 to 0-255

<br>

## PgDrawTriF(tri, f, surface, pygame) -> void
draws a triangle to a PyGame surface. uses the float for all channels, so it's grayscale

<br>

## PgDrawTriS(tri, f, surface, pygame) -> void
draws a triangle to a PyGame surface. multiplies the float by the triangle's colour to produce shading

<br>

## PgDrawTriOutl(tri, vector, surface, pygame) -> void
draws a triangle to a PyGame surface. only draws the outline and converts 0-1 to 0-255

<br>

## PgPixelShader(tri, pixelArray, pygame) -> void
draws a textured triangle to a PyGame pixel array. Still early on and definitely not the fastest.

<br>

## Tkinter

<br>

## TkDrawTriFL(tri, canvas) -> void
draws a triangle to a Tkinter canvas, with dynamic flat lighting

<br>

## TkDrawTriFLB(tri, canvas) -> void
draws a triangle to a Tkinter canvas, with baked flat lighting

<br>

## TkDrawTriRGB(tri, vector, canvas) -> void
draws a triangle to a Tkinter canvas. it's a vector so xyz is rgb

<br>

## TkDrawTriRGBF(tri, vector, surface, pygame) -> void
draws a triangle to a Tkinter canvas. converts 0-1 to 0-255

<br>

## TkDrawTriF(tri, f, surface, pygame) -> void
draws a triangle to a Tkinter canvas. uses the float for all channels, so it's grayscale

<br>

## TkDrawTriS(tri, f, surface, pygame) -> void
draws a triangle to a Tkinter canvas. multiplies the float by the triangle's colour to produce shading

<br>

## TkDrawTriOutl(tri, vector, surface, pygame) -> void
draws a triangle to a Tkinter canvas. only draws the outline and converts 0-1 to 0-255

<br>

## Lighting

<br>

## CheapLightingCalc(tri, *drawRay) -> float
returns the shade of a triangle, using cheap direction based lighting. optionally you can specify whether or not to add to the global rays list for drawing. (False by default)

<br>

## ExpensiveLightingCalc(tri) -> float
returns the shade of a triangle, using an expensive technique that checks for shadows.

<br>

## FlatLightingBaked(tri) -> float
returns the shade of a triangle, cheaply retrived from it's shade variable

<br>

## BakeLighting(thingList) -> void
saves the FlatLighting() calculation to each triangle's shade variable.

<br>

## "Rastering"
technically Rastering is converting triangles to lines or pixels, so here are those functions.

<br>

## TriToLines(tri) -> tuple
returns a tuple of lines to draw, given a triangle. Each line is a ray, with a start position and end position.

<br>

## TriToPixels(tri) -> tuple
returns a tuple of pixels to draw, given a triangle. Each line is a Vector2, with an x and y

<br><br>

# Custom Render Pipeline Functions

<br><br>

The above functions do pretty much everything in one function. Does all the matrix math for camera positioning and object rotation, projects them to the camera coordinates, and sorts based on depth. But what if you want more control?

<br>

## TransformTris(triangleList, rotation) -> triangle list
returns a list of rotated triangles. given a list of triangles, the new rotation, and camera object.

<br>

## TranslateTris(triangleList, position) -> triangle list
returns a list of translated triangles, given a list of triangles, the new position, and camera object.

<br>

## ViewTris(triangleList) -> triangle list
returns the list of viewed triangles, given a list of triangles, and camera object.

<br>

## ProjectTris(triangleList) -> triangle list
returns the list of projected triangles, given a list of triangles, and camera object.

<br>

**These functions should be done in order, so first Transform, then Translate, then View, then Project.**

<br>