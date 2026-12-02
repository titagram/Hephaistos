> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VRButton.html.md) · [API online](https://threejs.org/docs/pages/VRButton.html)

<a id="VRButton"></a>

# VRButton

A utility class for creating a button that allows to initiate immersive VR sessions based on WebXR. The button can be created with a factory method and then appended ot the website's DOM.

## Code Example

```js
document.body.appendChild( VRButton.createButton( renderer ) );
```

<a id="Import"></a>

## Import

VRButton is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { VRButton } from 'three/addons/webxr/VRButton.js';
```

## Static Properties

<a id="xrSessionIsGranted"></a>

### .xrSessionIsGranted : boolean

Whether a XR session has been granted or not.

Default is `false`.

## Static Methods

<a id="createButton"></a>

### .createButton( renderer : WebGLRenderer | WebGPURenderer, sessionInit : XRSessionInit ) : HTMLElement

Constructs a new VR button.

**renderer**

The renderer.

**sessionInit**

The a configuration object for the AR session.

**Returns:** The button or an error message if `immersive-ar` isn't supported.

<a id="registerSessionGrantedListener"></a>

### .registerSessionGrantedListener()

Registers a `sessiongranted` event listener. When a session is granted, the VRButton#xrSessionIsGranted flag will evaluate to `true`. This method is automatically called by the module itself so there should be no need to use it on app level.

<a id="Source"></a>

## Source

[examples/jsm/webxr/VRButton.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/VRButton.js)
