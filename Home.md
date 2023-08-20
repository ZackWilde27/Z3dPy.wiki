# Z3dPy v0.3.2 Wiki

number of wiki updates: 3

## Documentation

### Legend:
- Parameters marked with a * are optional
- Most arguments have a letter denoting type, capitals mean normalized.

### Basics

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/3D-Terms">Terminology</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Getting-Started">Getting Started - PyGame</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Tkinter">Getting Started - Tkinter</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Getting-Started-Pyglet">Getting Started - Pyglet</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Cameras">Cameras</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Meshes">Meshes</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Things">Things</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Rastering">Rastering</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Drawing-Triangles">Drawing Triangles</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Debug-Rastering">Debug Drawing</a>

### Features

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Z3dPyFast">z3dpyfast</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Flat-Lighting">Lighting</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Z3dPy-Physics">Physics</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Collisions">Collisions</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Rays">Rays</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Trains">Trains</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Dupes">Dupes</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Animated-Meshes">Animated Meshes</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Particle-System">Particles</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Layers">Layers</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Custom-Pipeline-Stages">Custom Pipeline Stages</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Pixel-Shaders">Pixel Shaders</a>

### Misc

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Best-Practices">Best Practices</a>

<br>

## Examples

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Flappy-Bird-Demo">Flappy Bird Demo</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Custom-Render-Pipeline">Custom Render Pipeline</a>

<br>

## Reference

<a href="https://github.com/ZackWilde27/pythonRasterizer/wiki/Classes">Classes</a>

<a href="https://github.com/ZackWilde27/pythonRasterizer/wiki/Functions">Functions</a>

<br>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/OOP-Wiki">Object-Oriented Version's Wiki</a>

<br>

## Quirks

* The default triSortAverage sorts triangles by their center point's distance from the camera, which can cause mistakes with larger triangles. Sorting method can be specified when calling raster functions

* -Y is up

* I'm Canadian, so functions involving colour are spelled like that.

<br>

## Known Issues

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/aa305b2e-c039-4971-840f-84a31090663d) means I don't know the why yet.

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/a0b09a29-711f-4f98-b394-6a2e4b48ec90) means I'm working on it, or it may already be fixed in the nightly version


* The pixel shaders' UV works fine with the built-in uvpln.obj, but seems to have problems outside that. ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/aa305b2e-c039-4971-840f-84a31090663d)

* The error message when internal camera isn't set no longer shows, the reason for crashing may not be clear. ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/a0b09a29-711f-4f98-b394-6a2e4b48ec90)

* LoadMesh() raises an error when the filename was not found, and a "/" is not in the name. ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/a0b09a29-711f-4f98-b394-6a2e4b48ec90)