Once you've got your rastered triangles:
```python
for tri in z3dpy.Raster():
```

My library has shortcuts for drawing triangles to a pygame or tkinter screen.

```python

# Pygame


# Greyscale, using the same float for each colour channel
z3dpy.PgDrawTriF(tri, 0.6, screen, pygame)

# RGB, using the supplied colour
z3dpy.PgDrawTriRGB(tri, [255, 212, 104], screen, pygame)

# RGB, but converts 0-1 to 0-255
z3dpy.PgDrawTriRGBF(tri, [1, 0.7, 0.5], screen, pygame)

# Outline, using the specified colour (converts 0-1 to 0-255)
z3dpy.PgDrawTriOutl(tri, [1, 0, 0], screen, pygame)

# Shading, multiplies the triangle's colour with a float
z3dpy.PgDrawTriS(tri, 0.8, screen, pygame)

# Dynamic Flat Lighting
z3dpy.PgDrawTriFL(tri, screen, pygame)

# Baked Flat Lighting
z3dpy.PgDrawTriFLB(tri, screen, pygame)


# Tkinter

# Same as PyGame

z3dpy.TkDrawTriF(tri, 0.8, canvas)

z3dpy.TkDrawTriRGB(tri, [255, 0, 0], canvas)

z3dpy.TkDrawTriRGBF(tri, [1, 0.7, 0.3], canvas)

z3dpy.TkDrawTriOutl(tri, [1, 0, 0], canvas)

z3dpy.TkDrawTriS(tri, 0.8, canvas)

z3dpy.TkDrawTriFL(tri, canvas)

z3dpy.TkDrawTriFLB(tri, canvas)


```

0.2.0+ includes an in-progress version of my texture shader:
```python
z3dpy.PgPixelShader(tri, pixelArray, *texture)
z3dpy.TkPixelShader(tri, canvas, *texture)
```
These show off the speed of Python, or should I say lack thereof

<br>

But, you may need to draw them manually, in which case:

## PyGame
```python
white = (255, 255, 255)

pygame.draw.polygon(screen, white, [(tri[0][0], tri[0][1]), (tri[1][0], tri[1][1]), (tri[2][0], tri[2][1])])
```

## Tkinter
```python
canvas.create_polygon([tri[0][0], tri[0][1], tri[1][0], tri[1][1], tri[2][0], tri[2][1]], fill='white')
```

## Graphics.py
```python
points = [Point(tri[0][0], tri[0][1]), Point(tri[1][0], tri[1][1]), Point(tri[2][0], tri[2][1])]

triangle = Polygon(points)
triangle.setFill(z3dpy.RGBToHex(z3dpy.TriGetColour(tri)))
triangle.draw(win)
```

## Pyglet
```python
def on_draw():
    myBatch = pyglet.graphics.Batch()
    window.clear()

    for tri in z3dpy.Raster():
        pyglet.shapes.Triangle(tri[0][0], tri[0][1], tri[1][0], tri[1][1], tri[2][0], tri[2][1], batch=myBatch)

    myBatch.draw()


```

## 100% Manually
I've also got "raster" functions, which converts a triangle into either lines or pixels.

```python
for pixel in z3dpy.TriToPixels(tri):
    x = pixel[0]
    y = pixel[1]

# Or

for line in z3dpy.TriToLines(tri):
    lineStart = line[0]
    sX = lineStart[0]
    sY = lineStart[1]

    lineEnd = line[1]
    eX = lineEnd[0]
    eY = lineEnd[1]
        
```

