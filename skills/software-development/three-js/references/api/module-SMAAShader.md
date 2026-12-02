> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-SMAAShader.html.md) · [API online](https://threejs.org/docs/pages/module-SMAAShader.html)

<a id="SMAAShader"></a>

# SMAAShader

<a id="Import"></a>

## Import

SMAAShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SMAAShader } from 'three/addons/shaders/SMAAShader.js';
```

WebGL port of Subpixel Morphological Antialiasing (SMAA) v2.8 Preset: SMAA 1x Medium (with color edge detection)

References:

*   [https://github.com/iryoku/smaa/releases/tag/v2.8](https://github.com/iryoku/smaa/releases/tag/v2.8)

<a id="Properties"></a>

## Properties

<a id="SMAABlendShader"></a>

### .SMAABlendShader : ShaderMaterial~Shader (inner, constant)

SMAA Blend shader.

<a id="SMAAEdgesShader"></a>

### .SMAAEdgesShader : ShaderMaterial~Shader (inner, constant)

SMAA Edges shader.

<a id="SMAAWeightsShader"></a>

### .SMAAWeightsShader : ShaderMaterial~Shader (inner, constant)

SMAA Weights shader.

<a id="Source"></a>

## Source

[examples/jsm/shaders/SMAAShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/SMAAShader.js)
