# z3dpy.Light( iType, vPosition, FStrength, fRadius, *vColour )

```python
myLight = z3dpy.Light( z3dpy.LIGHT_POINT, [12.0, 45.0, 23.52], 1.0, 50.0, (255, 0, 0) )

# When defining a sun light, vPosition is vRotation
mySunLight = z3dpy.Light( z3dpy.LIGHT_SUN, [45, 10, 0], 1.0, 50.0, (255, 0, 0) )
```

## Properties
- type

- position<br>When it's a LIGHT_POINT, this is the position, when it's a LIGHT_SUN, this is the direction

- strength

- radius

- colour

<br>

All light types are now the same light class with different type numbers.

<br>

## Shader

The easiest method would be to set the mesh's shader to SHADER_DYNAMIC, and add the lights to the z3dpy.lights list.
```python
z3dpy.lights.append(myLight)

myMesh.shader = z3dpy.SHADER_DYNAMIC

# A peek at SHADER_DYNAMIC:
def SHADER_DYNAMIC(tri):
    return VectorMul(tri[6], CheapLighting(tri))

# There are two functions to get the lighting colour of a tri. CheapLighting(tri, *lights), and ExpensiveLighting(tri, *lights, *thingsThatWillCastShadows)
# ExpensiveLighting will shoot rays towards the light source and check for collisions to create shadows. It's flat-lit per-triangle though so results can be mixed.

# These functions return a normalized colour and do not factor in the colour of the triangle, so SHADER_DYNAMIC will multiply it out to create the final colour.

```

<br>

## worldColour

worldColour is the ambient lighting, used to give colour to the dark areas

```python
# It's normalized, so white is (1.0, 1.0, 1.0)
z3dpy.worldColour = (0.1, 0.2, 0.3)
```
worldColour = (0.0, 0.0, 0.0)
![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/4e017eee-a240-4117-8bba-9c1a64632ba5) ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/36c960bb-94ac-4e58-889c-fa4714884408)


worldColour = (0.15, 0.15, 0.2)
![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/0aae6919-b18a-427d-a956-cf86cdc58fda) 
![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/caf17861-9828-4507-b81c-ea24585108d9)







<br>

## Baked Lighting

If an object is not going to move, it's lighting can be saved at the start and re-used cheaply.
To do this call BakeLighting() after defining the lights and things.
```python
myThing = z3dpy.Thing([myMesh], [0, 0, 0])

myLight = z3dpy.Light(z3dpy.LIGHT_POINT, [0, -5, 0], 1.0, 50.0, (255, 0, 0))

# BakeLighting(things, *bExpensive, *lights, *shadowCastersIfExpensive)
z3dpy.BakeLighting([myThing], False, [myLight])
```

Then the baked shade will show up in SHADER_STATIC
```python
myMesh.shader = z3dpy.SHADER_STATIC

# A peek at SHADER_STATIC:
def SHADER_STATIC(tri):
    return VectorMul(tri[6], tri[5])

while True:
    for tri in z3dpy.RenderThings([myThing]):
        # FormatTri(tri, is1D) turns a triangle into a list of x,y coordinates for drawing.
        # False -> ((x1, y1), (x2, y2), (x3, y3))
        # True -> (x1, y1, x2, y2, x3, y3)
        pygame.draw.polygon(surface, z3dpy.TriGetColour(tri), z3dpy.FormatTri(tri, False))
```