The Z3dPy Pixel Shader draws textured triangles, with a performance cost.

<br>

## Textures

Right now, the only way to avoid writing textures manually is using PgLoadTexture(filename, pygame)

You'll need NumPy installed.

```python
myTexture = z3dpy.PgLoadTexture("z3dpy/textures/thatOne.png", pygame)
```

But textures can be written manually, with enough patience.

Textures are a matrix, or list of lists, creating a grid.

```python
myTexture = [[[255, 255, 255, True], [0, 0, 0, True]], [[0, 0, 0, True], [255, 255, 255, True]]]
```

It might be easier to visualize if I write it like this:

```python
myTexture = [
                [[255, 255, 255, True], [0, 0, 0, True]], 
                [[0, 0, 0, True], [255, 255, 255, True]]
            ]
```
It's a 2x2 black and white checker pattern

Each colour has a transparency bool. False pixels are not drawn.

<br>

## Drawing

If you are using PyGame, convert your surface into a pixel array
```python
screen = pygame.display.set_mode((1280, 720))
screenArray = pygame.PixelArray(screen)
```

Now that you've got a texture, use PixelShader instead of DrawTri

```python
for tri in z3dpy.Raster():
    z3dpy.PgPixelShader(tri, screenArray, myTexture)
```