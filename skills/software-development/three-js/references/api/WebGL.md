> Three.js r187 · Addons / Capabilities · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WebGL.html.md) · [API online](https://threejs.org/docs/pages/WebGL.html)

<a id="WebGL"></a>

# WebGL

A utility module with basic WebGL 2 capability testing.

<a id="Import"></a>

## Import

WebGL is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import WebGL from 'three/addons/capabilities/WebGL.js';
```

## Static Methods

<a id="getWebGL2ErrorMessage"></a>

### .getWebGL2ErrorMessage() : HTMLDivElement

Returns a `div` element representing a formatted error message that can be appended in web sites if WebGL 2 isn't supported.

**Returns:** A `div` element representing a formatted error message that WebGL 2 isn't supported.

<a id="isColorSpaceAvailable"></a>

### .isColorSpaceAvailable( colorSpace : string ) : boolean

Returns `true` if the given color space is available. This method can only be used if WebGL 2 is supported.

**colorSpace**

The color space to test.

**Returns:** Whether the given color space is available or not.

<a id="isWebGL2Available"></a>

### .isWebGL2Available() : boolean

Returns `true` if WebGL 2 is available.

**Returns:** Whether WebGL 2 is available or not.

<a id="Source"></a>

## Source

[examples/jsm/capabilities/WebGL.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/capabilities/WebGL.js)
