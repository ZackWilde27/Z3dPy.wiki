Once you've got your rastered triangles:

```python
for tri in z3dpyOOP.RasterThings([myThing, myOtherThing], myCamera):
```

My module has shortcuts for drawing triangles to a pygame or tkinter screen.

```python
# Uses the float for each channel, producing greyscale
z3dpyOOP.PgDrawTriangleF(tri, float, surface, pygame)

# Multiplies the float by the colour of the triangle to shade it
z3dpyOOP.PgDrawTriangleS(tri, float, surface, pygame)

# Draws the triangle with the specified colour as a vector
z3dpyOOP.PgDrawTriangleRGB(tri, vColour, surface, pygame)

# Same as RGB, but converts 0-1 to 0-255
z3dpyOOP.PgDrawTriangleRGBF(tri, VColour, surface, pygame)

# Same as RGBF, but draws an outline
z3dpyOOP.PgDrawTriangleOutl(tri, VColour, surface, pygame)
```