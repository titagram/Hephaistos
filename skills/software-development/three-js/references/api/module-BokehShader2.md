> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-BokehShader2.html.md) · [API online](https://threejs.org/docs/pages/module-BokehShader2.html)

<a id="BokehShader2"></a>

# BokehShader2

<a id="Import"></a>

## Import

BokehShader2 is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { BokehShader, BokehDepthShader } from 'three/addons/shaders/BokehShader2.js';
```

<a id="Properties"></a>

## Properties

<a id="BokehShader"></a>

### .BokehShader : ShaderMaterial~Shader (inner, constant)

Depth-of-field shader with bokeh ported from [GLSL shader by Martins Upitis](http://blenderartists.org/forum/showthread.php?237488-GLSL-depth-of-field-with-bokeh-v2-4-\(update\)).

Requires #define RINGS and SAMPLES integers

<a id="Source"></a>

## Source

[examples/jsm/shaders/BokehShader2.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/BokehShader2.js)
