> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-HueSaturationShader.html.md) · [API online](https://threejs.org/docs/pages/module-HueSaturationShader.html)

<a id="HueSaturationShader"></a>

# HueSaturationShader

<a id="Import"></a>

## Import

HueSaturationShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { HueSaturationShader } from 'three/addons/shaders/HueSaturationShader.js';
```

<a id="Properties"></a>

## Properties

### .HueSaturationShader : ShaderMaterial~Shader (inner, constant)

Hue and saturation adjustment, [https://github.com/evanw/glfx.js](https://github.com/evanw/glfx.js).

hue: -1 to 1 (-1 is 180 degrees in the negative direction, 0 is no change, etc. saturation: -1 to 1 (-1 is solid gray, 0 is no change, and 1 is maximum contrast)

<a id="Source"></a>

## Source

[examples/jsm/shaders/HueSaturationShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/HueSaturationShader.js)
