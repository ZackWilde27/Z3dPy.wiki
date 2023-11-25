# Z3dPy v0.4.0 Wiki

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Home-0.3.2">0.3.2 wiki</a>

### Legend:
- Parameters marked with a * are optional
- Most arguments have a letter denoting type, capitals mean normalized.

<br>

## Getting Started
<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Basic-Scene-0.4">Making a Basic Scene</a>

<br>

## Objects

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Cameras-0.4">Cameras</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Meshes-0.4">Meshes</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Things-0.4">Things</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Lights-0.4">Lights</a>

<br>

## Drawing

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Drawing-Triangles-0.4.0">Drawing Triangles</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Debug-Drawing-0.4">Debug Drawing</a>

<br>

## Misc

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/AOBJ-Format">AOBJ Format Specifications</a>

<br>

## Quirks

* The default triSortAverage sorts triangles by their center point's distance from the camera, which can cause mistakes with larger triangles. Sorting method can be specified when calling raster functions

* -Y is up

* I'm Canadian, so functions involving colour are spelled like that.

<br>

## Known Issues



![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/aa305b2e-c039-4971-840f-84a31090663d) means I don't know the why yet.

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/a0b09a29-711f-4f98-b394-6a2e4b48ec90) means I'm working on it, or it may already be fixed in the nightly version


* Animated meshes are broken, I made a mistake somewhere. ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/a0b09a29-711f-4f98-b394-6a2e4b48ec90)

* The pixel shaders' UV works fine with the built-in uvpln.obj, but seems to have problems outside that. ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/aa305b2e-c039-4971-840f-84a31090663d)

* The error message when internal camera isn't set no longer shows, the reason for crashing may not be clear. ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/a0b09a29-711f-4f98-b394-6a2e4b48ec90)

* LoadMesh() raises an error when the filename was not found, and a "/" is not in the name. ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/a0b09a29-711f-4f98-b394-6a2e4b48ec90)