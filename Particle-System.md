Z3dPy features a particle system to easily create effects.

Emitters keep track of their particles, then when drawing, the template mesh is re-used to draw at each particle's location.

Create a mesh to serve as the template

```python

myMesh = z3dpy.LoadMesh("z3dpy/mesh/cube.obj")

```

Now create an emitter with some info about starting particles

```python

# Emitter(position, template, maximum, velocity, lifetime, active)
myEmitter = z3dpy.Emitter([0, 0, 0], myMesh, 100, [0, -5, 0], 15.0, True)

```

To get particles to spawn, call TickEmitters() during the draw loop

```python

z3dpy.TickEmitters([myEmitter])

# If you are using the internal list, TickEmitters() doesn't need an argument
#z3dpy.emitters.append(myEmitter)

```

Emitters will only spawn particles if they are active.

<br>


If you used the internal emitters list, Raster() will automatically draw particles on the third layer

But you can also draw them during a custom loop with

```python

for tri in z3dpy.RasterParts([myEmitter, myOtherEmitter, ...]):

```