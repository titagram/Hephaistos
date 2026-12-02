> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-FreiChenShader.html.md) · [API online](https://threejs.org/docs/pages/module-FreiChenShader.html)

<a id="FreiChenShader"></a>

# FreiChenShader

<a id="Import"></a>

## Import

FreiChenShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { FreiChenShader } from 'three/addons/shaders/FreiChenShader.js';
```

<a id="Properties"></a>

## Properties

### .FreiChenShader : ShaderMaterial~Shader (inner, constant)

Edge Detection Shader using Frei-Chen filter. Based on [http://rastergrid.com/blog/2011/01/frei-chen-edge-detector](http://rastergrid.com/blog/2011/01/frei-chen-edge-detector).

aspect: vec2 of (1/width, 1/height)

<a id="Source"></a>

## Source

[examples/jsm/shaders/FreiChenShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/FreiChenShader.js)
