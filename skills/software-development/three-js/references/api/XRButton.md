> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/XRButton.html.md) · [API online](https://threejs.org/docs/pages/XRButton.html)

<a id="XRButton"></a>

# XRButton

A utility class for creating a button that allows to initiate immersive XR sessions based on WebXR. The button can be created with a factory method and then appended ot the website's DOM.

Compared to [ARButton](ARButton.md) and [VRButton](VRButton.md), this class will try to offer an immersive AR session first. If the device does not support this type of session, it uses an immersive VR session.

## Code Example

```js
document.body.appendChild( XRButton.createButton( renderer ) );
```

<a id="Import"></a>

## Import

XRButton is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { XRButton } from 'three/addons/webxr/XRButton.js';
```

## Static Methods

<a id="createButton"></a>

### .createButton( renderer : WebGLRenderer | WebGPURenderer, sessionInit : XRSessionInit ) : HTMLElement

Constructs a new XR button.

**renderer**

The renderer.

**sessionInit**

The a configuration object for the AR session.

**Returns:** The button or an error message if WebXR isn't supported.

<a id="Source"></a>

## Source

[examples/jsm/webxr/XRButton.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/XRButton.js)
