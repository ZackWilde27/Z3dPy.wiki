Once you've got your rastered triangles:

```python
import z3dpyOOP as zp

for tri in zp.RasterThings([myThing, myOtherThing], myCamera):
```

My module has shortcuts for drawing triangles to a pygame or tkinter screen.

```python
# Uses the float for each channel, producing greyscale
zp.PgDrawTriangleF(tri, float, surface, pygame)

# Multiplies the float by the colour of the triangle to shade it
zp.PgDrawTriangleS(tri, float, surface, pygame)

# Draws the triangle with the specified colour as a vector
zp.PgDrawTriangleRGB(tri, vColour, surface, pygame)

# Same as RGB, but converts 0-1 to 0-255
zp.PgDrawTriangleRGBF(tri, VColour, surface, pygame)

# Same as RGBF, but draws an outline
zp.PgDrawTriangleOutl(tri, VColour, surface, pygame)
```