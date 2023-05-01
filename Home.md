# Z3dPy 0.0.4 Wiki

I'm new to writing documentation, so bear with me

also, 0.0.4 has a lot of new stuff, so I'm still updating the wiki

## Documentation

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Camera-Object">Camera Object</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Rasterization">Rasterization</a>

### Reference

<a href="https://github.com/ZackWilde27/pythonRasterizer/wiki/Classes">Classes</a>

<a href="https://github.com/ZackWilde27/pythonRasterizer/wiki/Functions">Functions</a>

## Examples

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Getting-Started">Getting Started</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Custom-Render-Pipeline">Custom Render Pipeline</a>

<a href="https://github.com/ZackWilde27/Z3dPy/wiki/Flappy-Bird-Demo">Flappy Bird Demo</a>

## Quirks

* X and Y normals are flipped, so use VectorMul(normal, Vector(-1, -1, 1)) to get the corrected vector. For flat shading you can simply max(-normal.y, 0)
* Simple clipping function, so if any point of a triangle goes behind the player, the whole triangle gets clipped. Fixing this soon.




