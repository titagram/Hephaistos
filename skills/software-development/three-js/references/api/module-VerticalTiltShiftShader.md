> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-VerticalTiltShiftShader.html.md) · [API online](https://threejs.org/docs/pages/module-VerticalTiltShiftShader.html)

<a id="VerticalTiltShiftShader"></a>

# VerticalTiltShiftShader

<a id="Import"></a>

## Import

VerticalTiltShiftShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { VerticalTiltShiftShader } from 'three/addons/shaders/VerticalTiltShiftShader.js';
```

<a id="Properties"></a>

## Properties

### .VerticalTiltShiftShader : ShaderMaterial~Shader (inner, constant)

Simple fake tilt-shift effect, modulating two pass Gaussian blur (see above) by vertical position

*   9 samples per pass
*   standard deviation 2.7
*   "h" and "v" parameters should be set to "1 / width" and "1 / height"
*   "r" parameter control where "focused" horizontal line lies

<a id="Source"></a>

## Source

[examples/jsm/shaders/VerticalTiltShiftShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/VerticalTiltShiftShader.js)
