Once you've got your rastered triangles:
```python
for tri in z3dpy.RasterThings(things)
```

My library has shortcuts for drawing triangles to a pygame or tkinter screen.

```python
# Pygame

# Greyscale, using the same float for each colour channel
z3dpy.PgDrawTriangleF(tri, 0.6, screen, pygame)


# RGB, using the supplied colour
z3dpy.PgDrawTriangleRGB(tri, z3dpy.Vector(255, 212, 104), screen, pygame)


# RGB, but converts 0-1 to 0-255
z3dpy.PgDrawTriangleRGBF(tri, z3dpy.Vector(1, 0.7, 0.5), screen, pygame)


# Outline, using the specified colour (converts 0-1 to 0-255)
z3dpy.PgDrawTriangleOutl(tri, z3dpy.Vector(1, 0, 0), screen, pygame)


# Shading, multiplies the triangle's colour with a float
z3dpy.PgDrawTriangleS(tri, 0.8, screen, pygame)


# Tkinter

# Greyscale, using the same float for each colour channel
z3dpy.TkDrawTriangleF(tri, 0.8, canvas)


# RGB, using the specified fill colour
z3dpy.TkDrawTriangleFill(tri, "blue", canvas)


# Outline, using the specified fill colour
z3dpy.TkDrawTriangleOutl(tri, "red", canvas)
```

I've also got my own drawing routines, which converts a triangle into either lines or pixels.

```python
white = (255, 255, 255)

for pixel in z3dpy.FillTrianglePixel(tri):
    x = pixel[0]
    y = pixel[1]
    # Now it can be drawn with anything

for line in z3dpy.FillTriangleLine(tri):
    lineStart = line[0]
    sX = lineStart[0]
    sY = lineStart[1]

    lineEnd = line[1]
    eX = lineEnd[0]
    eY = lineEnd[1]
    # Same thing
        
```

But, you may need to draw them manually, in which case:

## PyGame
```python
white = (255, 255, 255)

# Function Version:
pygame.draw.polygon(screen, white, [(tri[0][0], tri[0][1]), (tri[1][0], tri[1][1]), (tri[2][0], tri[2][1])])

# OOP Version:
pygame.draw.polygon(screen, white, [(tri.p1.x, tri.p1.y), (tri.p2.x, tri.p2.y), (tri.p3.x, tri.p3.y)])
```

## Tkinter
```python
# Function version:
canvas.create_polygon([tri[0][0], tri[0][1], tri[1][0], tri[1][1], tri[2][0], tri[2][1]], fill='white')

# OOP Version:
canvas.create_polygon([tri.p1.x, tri.p1.y, tri.p2.x, tri.p2.y, tri.p3.x, tri.p3.y], fill='white')
```

## Graphics.py
```python
# Function version:
points = [Point(tri[0][0], tri[0][1]), Point(tri[1][0], tri[1][1]), Point(tri[2][0], tri[2][1])]

# OOP version:
points = [Point(tri.p1.x, tri.p1.y), Point(tri.p2.x, tri.p2.y), Point(tri.p3.x, tri.p3.y)]

triangle = Polygon(points)
triangle.setFill('white')
triangle.draw(win)
```

