## Animated OBJ Format Specifications
<br>

It starts with the first OBJ file as usual, before an 'a' on it's own line, then
it switches to a format of "(vert number) x y z" for each vert that moves, and
a "next" on it's own line when a new frame begins.

The (vert number) in this case is 0-based, unlike OBJ faces which are 1-based

If the amount of verts changes
from one frame to the next, there will be a 'new' instead of 'next', followed by
the OBJ file of the next frame, before switching back after an 'a'.

FirstOBJFile<br>
...<br>
...<br>
...<br>
a<br>
0 1.2 3.4 5.6<br>
1 7.8 9.0 1.2<br>
next<br>
4 7.2 9.1 3.8<br>
97 5.2 6.1 1.1<br>
next<br>
next<br>
0 1.2 3.4 5.6<br>
1 7.8 9.0 1.2<br>
new<br>
AnotherOBJFile<br>
...<br>
...<br>
...<br>
a<br>
2 1.2 3.4 5.6<br>
3 7.8 9.0 1.2<br>
next<br>