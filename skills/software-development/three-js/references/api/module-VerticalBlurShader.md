> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-VerticalBlurShader.html.md) · [API online](https://threejs.org/docs/pages/module-VerticalBlurShader.html)

<a id="VerticalBlurShader"></a>

# VerticalBlurShader

<a id="Import"></a>

## Import

VerticalBlurShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { VerticalBlurShader } from 'three/addons/shaders/VerticalBlurShader.js';
```

<a id="Properties"></a>

## Properties

### .VerticalBlurShader : ShaderMaterial~Shader (inner, constant)

Two pass Gaussian blur filter (horizontal and vertical blur shaders)

*   see [http://www.cake23.de/traveling-wavefronts-lit-up.html](http://www.cake23.de/traveling-wavefronts-lit-up.html)
    
*   9 samples per pass
    
*   standard deviation 2.7
    
*   "h" and "v" parameters should be set to "1 / width" and "1 / height"
    

<a id="Source"></a>

## Source

[examples/jsm/shaders/VerticalBlurShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/VerticalBlurShader.js)
