> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-HorizontalBlurShader.html.md) · [API online](https://threejs.org/docs/pages/module-HorizontalBlurShader.html)

<a id="HorizontalBlurShader"></a>

# HorizontalBlurShader

<a id="Import"></a>

## Import

HorizontalBlurShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { HorizontalBlurShader } from 'three/addons/shaders/HorizontalBlurShader.js';
```

<a id="Properties"></a>

## Properties

### .HorizontalBlurShader : ShaderMaterial~Shader (inner, constant)

Two pass Gaussian blur filter (horizontal and vertical blur shaders).

References:

*   [http://www.cake23.de/traveling-wavefronts-lit-up.html](http://www.cake23.de/traveling-wavefronts-lit-up.html).
    
*   9 samples per pass
    
*   standard deviation 2.7
    
*   "h" and "v" parameters should be set to "1 / width" and "1 / height"
    

<a id="Source"></a>

## Source

[examples/jsm/shaders/HorizontalBlurShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/HorizontalBlurShader.js)
