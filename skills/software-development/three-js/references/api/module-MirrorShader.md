> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-MirrorShader.html.md) · [API online](https://threejs.org/docs/pages/module-MirrorShader.html)

<a id="MirrorShader"></a>

# MirrorShader

<a id="Import"></a>

## Import

MirrorShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { MirrorShader } from 'three/addons/shaders/MirrorShader.js';
```

<a id="Properties"></a>

## Properties

### .MirrorShader : ShaderMaterial~Shader (inner, constant)

Copies half the input to the other half.

side: side of input to mirror (0 = left, 1 = right, 2 = top, 3 = bottom).

<a id="Source"></a>

## Source

[examples/jsm/shaders/MirrorShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/MirrorShader.js)
