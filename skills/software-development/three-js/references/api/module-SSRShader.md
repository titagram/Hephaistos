> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-SSRShader.html.md) · [API online](https://threejs.org/docs/pages/module-SSRShader.html)

<a id="SSRShader"></a>

# SSRShader

<a id="Import"></a>

## Import

SSRShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import * as SSRShader from 'three/addons/shaders/SSRShader.js';
```

A collection of shaders used for SSR.

References:

*   [3D Game Shaders For Beginners, Screen Space Reflection (SSR)](https://lettier.github.io/3d-game-shaders-for-beginners/screen-space-reflection.html).

<a id="Properties"></a>

## Properties

<a id="SSRBlurShader"></a>

### .SSRBlurShader : ShaderMaterial~Shader (inner, constant)

SSR Blur shader.

<a id="SSRDepthShader"></a>

### .SSRDepthShader : ShaderMaterial~Shader (inner, constant)

SSR Depth shader.

### .SSRShader : ShaderMaterial~Shader (inner, constant)

SSR shader.

<a id="Source"></a>

## Source

[examples/jsm/shaders/SSRShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/SSRShader.js)
