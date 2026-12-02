> Three.js r187 · Addons / Csm · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CSMHelper.html.md) · [API online](https://threejs.org/docs/pages/CSMHelper.html)

*Inheritance: EventDispatcher → Object3D → Group →*

<a id="CSMHelper"></a>

# CSMHelper

A helper for visualizing the cascades of a CSM instance.

<a id="Import"></a>

## Import

CSMHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { CSMHelper } from 'three/addons/csm/CSMHelper.js';
```

<a id="Constructor"></a>

## Constructor

### new CSMHelper( csm : CSM | CSMShadowNode )

Constructs a new CSM helper.

**csm**

The CSM instance to visualize.

<a id="Properties"></a>

## Properties

<a id="csm"></a>

### .csm : CSM | CSMShadowNode

The CSM instance to visualize.

<a id="displayFrustum"></a>

### .displayFrustum : boolean

Whether to display the CSM frustum or not.

Default is `true`.

<a id="displayPlanes"></a>

### .displayPlanes : boolean

Whether to display the cascade planes or not.

Default is `true`.

<a id="displayShadowBounds"></a>

### .displayShadowBounds : boolean

Whether to display the shadow bounds or not.

Default is `true`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Group#dispose](https://threejs.org/docs/pages/Group.html#dispose)

### .update()

Updates the helper. This method should be called in the app's animation loop.

<a id="updateVisibility"></a>

### .updateVisibility()

This method must be called if one of the `display*` properties is changed at runtime.

<a id="Source"></a>

## Source

[examples/jsm/csm/CSMHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/csm/CSMHelper.js)
