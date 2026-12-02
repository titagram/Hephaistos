> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ARButton.html.md) · [API online](https://threejs.org/docs/pages/ARButton.html)

<a id="ARButton"></a>

# ARButton

A utility class for creating a button that allows to initiate immersive AR sessions based on WebXR. The button can be created with a factory method and then appended to the website's DOM.

## Code Example

```js
document.body.appendChild( ARButton.createButton( renderer ) );
```

<a id="Import"></a>

## Import

ARButton is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ARButton } from 'three/addons/webxr/ARButton.js';
```

## Static Methods

<a id="createButton"></a>

### .createButton( renderer : WebGLRenderer | WebGPURenderer, sessionInit : XRSessionInit ) : HTMLElement

Constructs a new AR button.

**renderer**

The renderer.

**sessionInit**

The a configuration object for the AR session.

**Returns:** The button or an error message if `immersive-ar` isn't supported.

<a id="Source"></a>

## Source

[examples/jsm/webxr/ARButton.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/ARButton.js)
