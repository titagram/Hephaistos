> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-RGBShiftShader.html.md) · [API online](https://threejs.org/docs/pages/module-RGBShiftShader.html)

<a id="RGBShiftShader"></a>

# RGBShiftShader

<a id="Import"></a>

## Import

RGBShiftShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { RGBShiftShader } from 'three/addons/shaders/RGBShiftShader.js';
```

<a id="Properties"></a>

## Properties

### .RGBShiftShader : ShaderMaterial~Shader (inner, constant)

RGB Shift Shader Shifts red and blue channels from center in opposite directions Ported from https://web.archive.org/web/20090820185047/http://kriss.cx/tom/2009/05/rgb-shift/ by Tom Butterworth / https://web.archive.org/web/20090810054752/http://kriss.cx/tom/

amount: shift distance (1 is width of input) angle: shift angle in radians

<a id="Source"></a>

## Source

[examples/jsm/shaders/RGBShiftShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/RGBShiftShader.js)
