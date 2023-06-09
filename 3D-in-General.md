Considering we're on GitHub, this may seem redundant, but for completeness/accessibility, here's my guide to 3D in general.

<br>

## What is a Vector?
A vector is a location in 3D space, with an x, y, and z

<br>

## Direction vs Location?
A vector can either be a direction, or a location. 

A location is raw coordinates

A direction is normalized, meaning the x, y, and z go from -1 to 1, indicating the direction along the particular axis.

<br>

## What is a Normal?
A normal is a direction vector, indicating the direction that something is facing. This is useful for many things, like lighting and culling.

<br>

## What is a Matrix?
Put simply, a matrix is a list of lists, forming a grid.

Using this, you can turn many complicated formulas into matrixes that are optimized for vectors, and handled by the same function.

<br>