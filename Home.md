# Z3dPy v0.2.4 Wiki

Updated Wiki Counter: 3

## Documentation

### Basics

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Getting-Started">Getting Started - PyGame</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Tkinter">Getting Started - Tkinter</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Camera-Object">Cameras</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Things">Things</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Rastering">Rastering</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Drawing-Triangles">Drawing Triangles</a>

### Features

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Lighting">Lighting</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Z3dPy-Physics">Physics</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Collisions">Collisions</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Trains">Trains</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Animated-Meshes">Animated Meshes</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Particle-System">Particles</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Rays">Rays</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Z3dPyFast">Z3dpyFast</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Debug-Rastering">Debug Drawing</a>

### Misc

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Best-Practices">Best Practices</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/How-Does-That-Even-Work-Projection">How Projection</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Custom-Pipeline-Stages">Custom Pipeline Stages</a>



## Reference

<a href="https://github.com/ZackWilde27/pythonRasterizer/wiki/Classes">Classes</a>

<a href="https://github.com/ZackWilde27/pythonRasterizer/wiki/Functions">Functions</a>

## Examples

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Flappy-Bird-Demo">Flappy Bird Demo</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Custom-Render-Pipeline">Custom Render Pipeline</a>


## Quirks

* The default triSortAverage sorts triangles by their center point's distance from the camera, which can cause mistakes with larger triangles. Sorting method can be specified when calling raster functions

* -Y is up

* I'm Canadian, so functions involving colour are spelled like that.

* I don't know why, but on Windows, running a script through Visual Studio Code can cause issues, and it's slower.

## Known Issues

* The pixel shaders' UV works fine within the 0-1 square, but seems to have problems outside that.

* Rays sometimes disappear because they are really small triangles, and the default render pipeline culls back-faces.

* Lights seem to have a much bigger radius in the Z direction.

* Tri world position is slightly off for some reason. This may cause incorrect shadows with ExpensiveLightingCalc().

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/OOP-Wiki">Object-Oriented Version</a>




