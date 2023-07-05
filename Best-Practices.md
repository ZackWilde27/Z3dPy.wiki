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