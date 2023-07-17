Here are some tips and tricks to explain some of the inner workings. This will continue to update.

## Internal Camera
Setting the internal camera basically means calculating the view matrix. Anything involving matrixes gets costly, so it should be called as sparingly as possible.

Ideally, it should only be called when the camera moves, but implementing checks for that might decrease the speed further.

If you've got a static camera, you can call it once at the start and then leave it, but a movable camera needs to be updated at most once per frame.

<br>

## Rotating Vectors
When rotating vectors by all 3 axis, the order of operations is:

RotateX -> RotateZ -> RotateY

For a first person camera, roll isn't really needed that often, so RotateX -> RotateY usually works fine.

<br>

## Matrixes
Multiplying matrixes together is not nearly as costly as multiplying a matrix to a vector, so if you're using multiple matrixes, multiply them together before multiplying with the vector.

<br>

## Meshes

While the culling routine makes sure that triangles facing away from the camera are removed immediately, it's still faster to not even deal with the
tris in the first place.

For example, my flappy bird clone always shows the bird from one angle so...

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/606d0bbb-fd4c-49a0-b2ff-bb2e9e41df01)

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/9cd2c02a-c7da-4ad0-ba4b-8ea205587735)


