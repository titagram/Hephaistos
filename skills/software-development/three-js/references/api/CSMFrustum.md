> Three.js r187 · Addons / Csm · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CSMFrustum.html.md) · [API online](https://threejs.org/docs/pages/CSMFrustum.html)

<a id="CSMFrustum"></a>

# CSMFrustum

Represents the frustum of a CSM instance.

<a id="Import"></a>

## Import

CSMFrustum is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { CSMFrustum } from 'three/addons/csm/CSMFrustum.js';
```

<a id="Constructor"></a>

## Constructor

### new CSMFrustum( data : CSMFrustum~Data )

Constructs a new CSM frustum.

**data**

The CSM data.

<a id="Properties"></a>

## Properties

<a id="vertices"></a>

### .vertices : Object

An object representing the vertices of the near and far plane in view space.

<a id="zFar"></a>

### .zFar : number

The zFar value.

<a id="zNear"></a>

### .zNear : number

The zNear value. This value depends on whether the CSM is used with WebGL or WebGPU. Both API use different conventions for their projection matrices.

<a id="Methods"></a>

## Methods

<a id="setFromProjectionMatrix"></a>

### .setFromProjectionMatrix( projectionMatrix : Matrix4, maxFar : number ) : Object

Setups this CSM frustum from the given projection matrix and max far value.

**projectionMatrix**

The projection matrix, usually of the scene's camera.

**maxFar**

The maximum far value.

**Returns:** An object representing the vertices of the near and far plane in view space.

<a id="split"></a>

### .split( breaks : Array.<number>, target : Array.<CSMFrustum> )

Splits the CSM frustum by the given array. The new CSM frustum are pushed into the given target array.

**breaks**

An array of numbers in the range `[0,1]` the defines how the CSM frustum should be split up.

**target**

The target array that holds the new CSM frustums.

<a id="toSpace"></a>

### .toSpace( cameraMatrix : Matrix4, target : CSMFrustum )

Transforms the given target CSM frustum into the different coordinate system defined by the given camera matrix.

**cameraMatrix**

The matrix that defines the new coordinate system.

**target**

The CSM to convert.

## Type Definitions

<a id="Data"></a>

### .Data

Constructor data of `CSMFrustum`.

**webGL**  
boolean

Whether this CSM frustum is used with WebGL or WebGPU.

**reversedDepth**  
boolean

Whether reversed depth buffer is enabled.

**projectionMatrix**  
[Matrix4](Matrix4.md)

A projection matrix usually of the scene's camera.

**maxFar**  
number

The maximum far value.

<a id="Source"></a>

## Source

[examples/jsm/csm/CSMFrustum.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/csm/CSMFrustum.js)
