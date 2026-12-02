> Three.js r187 · Addons / Csm · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CSM.html.md) · [API online](https://threejs.org/docs/pages/CSM.html)

<a id="CSM"></a>

# CSM

An implementation of Cascade Shadow Maps (CSM).

This module can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), use [CSMShadowNode](CSMShadowNode.md) instead.

<a id="Import"></a>

## Import

CSM is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { CSM } from 'three/addons/csm/CSM.js';
```

<a id="Constructor"></a>

## Constructor

### new CSM( data : CSM~Data )

Constructs a new CSM instance.

**data**

The CSM data.

<a id="Classes"></a>

## Classes

[CSM](CSM.md)

<a id="Properties"></a>

## Properties

<a id="breaks"></a>

### .breaks : Array.<number>

An array of numbers in the range `[0,1]` the defines how the mainCSM frustum should be split up.

<a id="camera"></a>

### .camera : Camera

The scene's camera.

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

<a id="lightDirection"></a>

### .lightDirection : Vector3

The light direction.

<a id="lightFar"></a>

### .lightFar : number

The light far value.

Default is `2000`.

<a id="lightIntensity"></a>

### .lightIntensity : number

The light intensity.

Default is `3`.

<a id="lightMargin"></a>

### .lightMargin : number

The light margin.

Default is `200`.

<a id="lightNear"></a>

### .lightNear : number

The light near value.

Default is `1`.

<a id="lights"></a>

### .lights : Array.<DirectionalLight>

An array of directional lights which cast the shadows for the different cascades. There is one directional light for each cascade.

<a id="mainFrustum"></a>

### .mainFrustum : CSMFrustum

The main frustum.

<a id="maxFar"></a>

### .maxFar : number

The maximum far value.

Default is `100000`.

<a id="mode"></a>

### .mode : 'practical' | 'uniform' | 'logarithmic' | 'custom'

The frustum split mode.

Default is `'practical'`.

<a id="parent"></a>

### .parent : Object3D

The parent object, usually the scene.

<a id="shaders"></a>

### .shaders : Map.<Material, Object>

A Map holding enhanced material shaders.

<a id="shadowBias"></a>

### .shadowBias : number

The shadow bias.

Default is `0.000001`.

<a id="shadowMapSize"></a>

### .shadowMapSize : number

The shadow map size.

Default is `2048`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

### .remove()

Applications must call this method when they remove the CSM usage from their scene.

<a id="setupMaterial"></a>

### .setupMaterial( material : Material )

Applications must call this method for all materials that should be affected by CSM.

**material**

The material to setup for CSM support.

### .update()

Updates the CSM. This method must be called in your animation loop before calling `renderer.render()`.

<a id="updateFrustums"></a>

### .updateFrustums()

Applications must call this method every time they change camera or CSM settings.

## Type Definitions

<a id="Data"></a>

### .Data

Constructor data of `CSM`.

**camera**  
[Camera](Camera.md)

The scene's camera.

**parent**  
[Object3D](Object3D.md)

The parent object, usually the scene.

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

**shadowMapSize**  
number

The shadow map size.

Default is `2048`.

**shadowBias**  
number

The shadow bias.

Default is `0.000001`.

**lightDirection**  
[Vector3](Vector3.md)

The light direction.

**lightIntensity**  
number

The light intensity.

Default is `3`.

**lightNear**  
number

The light near value.

Default is `1`.

**lightNear**  
number

The light far value.

Default is `2000`.

**lightMargin**  
number

The light margin.

Default is `200`.

<a id="Source"></a>

## Source

[examples/jsm/csm/CSM.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/csm/CSM.js)
