> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-DepthLimitedBlurShader.html.md) · [API online](https://threejs.org/docs/pages/module-DepthLimitedBlurShader.html)

<a id="DepthLimitedBlurShader"></a>

# DepthLimitedBlurShader

<a id="Import"></a>

## Import

DepthLimitedBlurShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { DepthLimitedBlurShader, BlurShaderUtils } from 'three/addons/shaders/DepthLimitedBlurShader.js';
```

<a id="Properties"></a>

## Properties

### .DepthLimitedBlurShader : ShaderMaterial~Shader (inner, constant)

A separable Gaussian blur shader that limits blurring across depth discontinuities, stopping when the view-space depth difference to a neighboring sample exceeds `depthCutoff`. This preserves edges and avoids bleeding across them.

Used by [SAOPass](SAOPass.md).

<a id="Source"></a>

## Source

[examples/jsm/shaders/DepthLimitedBlurShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/DepthLimitedBlurShader.js)
