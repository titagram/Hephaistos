> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-HorizontalTiltShiftShader.html.md) · [API online](https://threejs.org/docs/pages/module-HorizontalTiltShiftShader.html)

<a id="HorizontalTiltShiftShader"></a>

# HorizontalTiltShiftShader

<a id="Import"></a>

## Import

HorizontalTiltShiftShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { HorizontalTiltShiftShader } from 'three/addons/shaders/HorizontalTiltShiftShader.js';
```

<a id="Properties"></a>

## Properties

### .HorizontalTiltShiftShader : ShaderMaterial~Shader (inner, constant)

Simple fake tilt-shift effect, modulating two pass Gaussian blur (see above) by vertical position.

*   9 samples per pass
*   standard deviation 2.7
*   "h" and "v" parameters should be set to "1 / width" and "1 / height"
*   "r" parameter control where "focused" horizontal line lies

<a id="Source"></a>

## Source

[examples/jsm/shaders/HorizontalTiltShiftShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/HorizontalTiltShiftShader.js)
