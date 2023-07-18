Z3dPy features a particle system to easily create effects.

Emitters keep track of their particles, then when drawing, the template mesh is re-used to draw at each particle's location.

Create a mesh to serve as the template

```python

myMesh = z3dpy.LoadMesh("z3dpy/mesh/cube.obj")

```

Now create an emitter with some info about starting particles

```python

# Emitter(position, template, maximum, velocity, lifetime, gravity)
myEmitter = z3dpy.Emitter([0, 0, 0], myMesh, 100, [0, -5, 0], 15.0, [0, 9.8, 0])

```

To get particles to spawn, call HandleEmitters() during the draw loop

```python

z3dpy.HandleEmitters([myEmitter])

# If you are using the internal list, HandleEmitters() doesn't need an argument
#z3dpy.emitters.append(myEmitter)

```

<br>


If you used the internal emitters list, Raster() will automatically draw particles on the third layer

But you can also draw them during a custom loop with

```python

for tri in z3dpy.RasterThings([myThing, myOtherThing], [myEmitter, myOtherEmitter, ...]):

```