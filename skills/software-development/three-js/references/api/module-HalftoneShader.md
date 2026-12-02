> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-HalftoneShader.html.md) · [API online](https://threejs.org/docs/pages/module-HalftoneShader.html)

<a id="HalftoneShader"></a>

# HalftoneShader

<a id="Import"></a>

## Import

HalftoneShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { HalftoneShader } from 'three/addons/shaders/HalftoneShader.js';
```

<a id="Properties"></a>

## Properties

### .HalftoneShader : ShaderMaterial~Shader (inner, constant)

RGB Halftone shader.

Used by [HalftonePass](HalftonePass.md).

Shape (1 = Dot, 2 = Ellipse, 3 = Line, 4 = Square, 5 = Diamond) Blending Mode (1 = Linear, 2 = Multiply, 3 = Add, 4 = Lighter, 5 = Darker)

<a id="Source"></a>

## Source

[examples/jsm/shaders/HalftoneShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/HalftoneShader.js)
