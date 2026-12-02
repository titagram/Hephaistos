> Three.js r187 · Addons / Csm · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CSMShadowNode.html.md) · [API online](https://threejs.org/docs/pages/CSMShadowNode.html)

*Inheritance: EventDispatcher → Node → ShadowBaseNode →*

<a id="CSMShadowNode"></a>

# CSMShadowNode

An implementation of Cascade Shadow Maps (CSM).

This module can only be used with [WebGPURenderer](WebGPURenderer.md). When using [WebGLRenderer](WebGLRenderer.md), use [CSM](CSM.md) instead.

<a id="Import"></a>

## Import

CSMShadowNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { CSMShadowNode } from 'three/addons/csm/CSMShadowNode.js';
```

<a id="Constructor"></a>

## Constructor

### new CSMShadowNode( light : DirectionalLight, data : CSMShadowNode~Data )

Constructs a new CSM shadow node.

**light**

The CSM light.

**data**

The CSM data.

Default is `{}`.

<a id="Properties"></a>

## Properties

<a id="breaks"></a>

### .breaks : Array.<number>

An array of numbers in the range `[0,1]` the defines how the mainCSM frustum should be split up.

<a id="camera"></a>

### .camera : Camera

The scene's camera.

Default is `null`.

<a id="cascades"></a>

### .cascades : number

The number of cascades.

Default is `3`.

<a id="customSplitsCallback"></a>

### .customSplitsCallback : function

Custom split callback when using `mode='custom'`.

<a id="fade"></a>

### .fade : boolean

Whether to fade between cascades or not.

Default is `false`.

<a id="frustums"></a>

### .frustums : Array.<CSMFrustum>

An array of frustums representing the cascades.

<a id="lightMargin"></a>

### .lightMargin : number

The light margin.

Default is `200`.

<a id="lights"></a>

### .lights : Array.<DirectionalLight>

An array of directional lights which cast the shadows for the different cascades. There is one directional light for each cascade.

<a id="mainFrustum"></a>

### .mainFrustum : CSMFrustum

The main frustum.

Default is `null`.

<a id="maxFar"></a>

### .maxFar : number

The maximum far value.

Default is `100000`.

<a id="mode"></a>

### .mode : 'practical' | 'uniform' | 'logarithmic' | 'custom'

The frustum split mode.

Default is `'practical'`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [ShadowBaseNode#dispose](https://threejs.org/docs/pages/ShadowBaseNode.html#dispose)

<a id="updateFrustums"></a>

### .updateFrustums()

Applications must call this method every time they change camera or CSM settings.

## Type Definitions

<a id="Data"></a>

### .Data

Constructor data of `CSMShadowNode`.

**cascades**  
number

The number of cascades.

Default is `3`.

**maxFar**  
number

The maximum far value.

Default is `100000`.

**mode**  
'practical' | 'uniform' | 'logarithmic' | 'custom'

The frustum split mode.

Default is `'practical'`.

**customSplitsCallback**  
function

Custom split callback when using `mode='custom'`.

**lightMargin**  
number

The light margin.

Default is `200`.

<a id="Source"></a>

## Source

[examples/jsm/csm/CSMShadowNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/csm/CSMShadowNode.js)
