> Three.js r187 · Addons / Utils · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-CameraUtils.html.md) · [API online](https://threejs.org/docs/pages/module-CameraUtils.html)

<a id="CameraUtils"></a>

# CameraUtils

<a id="Import"></a>

## Import

CameraUtils is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import * as CameraUtils from 'three/addons/utils/CameraUtils.js';
```

<a id="Methods"></a>

## Methods

<a id="frameCorners"></a>

### .frameCorners( camera : PerspectiveCamera, bottomLeftCorner : Vector3, bottomRightCorner : Vector3, topLeftCorner : Vector3, estimateViewFrustum : boolean ) (inner)

Set projection matrix and the orientation of a perspective camera to exactly frame the corners of an arbitrary rectangle. NOTE: This function ignores the standard parameters; do not call `updateProjectionMatrix()` after this.

**camera**

The camera.

**bottomLeftCorner**

The bottom-left corner point.

**bottomRightCorner**

The bottom-right corner point.

**topLeftCorner**

The top-left corner point.

**estimateViewFrustum**

If set to `true`, the function tries to estimate the camera's FOV.

Default is `false`.

<a id="Source"></a>

## Source

[examples/jsm/utils/CameraUtils.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/utils/CameraUtils.js)
