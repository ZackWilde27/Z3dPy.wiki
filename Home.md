# Z3dPy v0.2.4 Wiki

Updated Wiki Counter: 4

## Documentation

### Basics

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Getting-Started">Getting Started - PyGame</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Tkinter">Getting Started - Tkinter</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Camera-Object">Cameras</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Meshes">Meshes</a>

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

<br>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/OOP-Wiki">Object-Oriented Version's Wiki</a>


## Quirks

* The default triSortAverage sorts triangles by their center point's distance from the camera, which can cause mistakes with larger triangles. Sorting method can be specified when calling raster functions

* -Y is up

* I'm Canadian, so functions involving colour are spelled like that.

* I don't know why, but on Windows, running a script through Visual Studio Code can cause issues, and it's slower.

## Known Issues

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/aa305b2e-c039-4971-840f-84a31090663d) means I don't know the why yet.

![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/a0b09a29-711f-4f98-b394-6a2e4b48ec90) means I'm working on it, or it may already be fixed in the nightly version



* The pixel shaders' UV works fine within the 0-1 square, but seems to have problems outside that. ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/aa305b2e-c039-4971-840f-84a31090663d)

* Rays sometimes disappear because they are really small triangles, and the default render pipeline culls back-faces. ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/a0b09a29-711f-4f98-b394-6a2e4b48ec90)

* Lights seem to have a much bigger radius in the Z direction. ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/aa305b2e-c039-4971-840f-84a31090663d)

* Tri world position is slightly off for some reason. This may cause incorrect shadows with ExpensiveLightingCalc(). ![image](https://github.com/ZackWilde27/Z3dPy/assets/115175938/aa305b2e-c039-4971-840f-84a31090663d)




