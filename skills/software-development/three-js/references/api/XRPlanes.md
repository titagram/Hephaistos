> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/XRPlanes.html.md) · [API online](https://threejs.org/docs/pages/XRPlanes.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="XRPlanes"></a>

# XRPlanes

A utility class for the WebXR Plane Detection Module. If planes are detected by WebXR, this class will automatically add them as thin box meshes to the scene when below code snippet is used.

## Code Example

```js
const planes = new XRPlanes( renderer );
scene.add( planes );
```

<a id="Import"></a>

## Import

XRPlanes is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { XRPlanes } from 'three/addons/webxr/XRPlanes.js';
```

<a id="Constructor"></a>

## Constructor

### new XRPlanes( renderer : WebGLRenderer | WebGPURenderer )

Constructs a new XR plane container.

**renderer**

The renderer.

<a id="Source"></a>

## Source

[examples/jsm/webxr/XRPlanes.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/XRPlanes.js)
