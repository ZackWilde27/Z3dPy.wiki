# Z3dPy v0.4.0 Wiki

### Legend:
- Parameters marked with a * are optional
- Most arguments have a letter denoting type, capitals mean normalized.

<br>

## Getting Started
<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Basic-Scene-0.4">Making a Basic Scene</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Making-a-Basic-Game">Making a Basic Game</a>

<br>

## Objects

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Cameras-0.4">Cameras</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Meshes-0.4">Meshes</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Animated-Meshes">Animated Meshes</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Things-0.4">Things</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Lights-0.4">Lights</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Rays">Rays</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Emitters">Emitters</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Trains">Trains</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/List-Objects">List Objects</a>

<br>

## Drawing

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Materials">Materials</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Rendering">Rendering</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Drawing-Triangles-0.4.0">Drawing Triangles</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Debug-Drawing-0.4">Debug Drawing</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/My-Screen-Is-Flipped">The screen is upside-down</a>

<br>

## Reference

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Functions-0.4">All Functions</a>

<br>

## Misc

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Z3dPyFast">Z3dPyFast</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Z3dPy-Map-Editor">Z3dPy Map Editor</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/AOBJ-Format">AnimatedOBJ Format Specifications</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Home-0.3.2">0.3.2 wiki</a>

<br>

## Quirks

* The default TriSortAverage sorts triangles by their center point's distance from the camera, which can cause mistakes with larger triangles. Sorting method can be specified when calling raster functions

* -Y is up

* I'm Canadian, so functions involving colour are spelled like that.

<br>

## Known Issues

Tags:

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/aa305b2e-c039-4971-840f-84a31090663d)

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/a0b09a29-711f-4f98-b394-6a2e4b48ec90)

* The pixel shaders' UV works fine with the built-in uvpln.obj, but seems to have problems outside that. ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/aa305b2e-c039-4971-840f-84a31090663d)