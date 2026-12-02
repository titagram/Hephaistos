> Three.js r187 · Addons / Capabilities · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WebGPU.html.md) · [API online](https://threejs.org/docs/pages/WebGPU.html)

<a id="WebGPU"></a>

# WebGPU

A utility module with basic WebGPU capability testing.

<a id="Import"></a>

## Import

WebGPU is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import WebGPU from 'three/addons/capabilities/WebGPU.js';
```

## Static Methods

<a id="getErrorMessage"></a>

### .getErrorMessage() : HTMLDivElement

Returns a `div` element representing a formatted error message that can be appended in web sites if WebGPU isn't supported.

**Returns:** A `div` element representing a formatted error message that WebGPU isn't supported.

<a id="isAvailable"></a>

### .isAvailable() : boolean

Returns `true` if WebGPU is available.

**Returns:** Whether WebGPU is available or not.

<a id="Source"></a>

## Source

[examples/jsm/capabilities/WebGPU.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/capabilities/WebGPU.js)
