> Three.js r187 · Addons / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SunLightShadow.html.md) · [API online](https://threejs.org/docs/pages/SunLightShadow.html)

*Inheritance: LightShadow →*

<a id="SunLightShadow"></a>

# SunLightShadow

Represents the shadow configuration of [SunLight](SunLight.md), using two cascaded shadow maps (CSM).

The shadow camera projection is fitted automatically to slices of the view frustum, up to a distance of `camera.far` (or the view camera's far plane, whichever is smaller), and adjacent cascades blend into each other over a small depth range. `camera.left/right/top/bottom` are ignored.

The default `mapSize` is `1024x1024` per cascade.

<a id="Import"></a>

## Import

SunLightShadow is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SunLightShadow } from 'three/addons/lights/SunLightShadow.js';
```

<a id="Constructor"></a>

## Constructor

### new SunLightShadow()

Constructs a new sun light shadow.

<a id="Properties"></a>

## Properties

<a id="isSunLightShadow"></a>

### .isSunLightShadow : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="getCamera"></a>

### .getCamera( cascadeIndex : number ) : OrthographicCamera

Returns the shadow camera of the given cascade.

**cascadeIndex**

The cascade index.

Default is `0`.

**Overrides:** [LightShadow#getCamera](LightShadow.md#getCamera)

**Returns:** The shadow camera.

<a id="getFrustum"></a>

### .getFrustum( cascadeIndex : number ) : Frustum

Returns the shadow camera frustum of the given cascade. Used internally by the renderer to cull objects.

**cascadeIndex**

The cascade index.

Default is `0`.

**Overrides:** [LightShadow#getFrustum](LightShadow.md#getFrustum)

**Returns:** The shadow camera frustum.

<a id="getMatrix"></a>

### .getMatrix( cascadeIndex : number ) : Matrix4

Returns the shadow matrix of the given cascade.

**cascadeIndex**

The cascade index.

Default is `0`.

**Returns:** The shadow matrix.

<a id="updateMatrices"></a>

### .updateMatrices( light : Light, viewCamera : Camera )

Update the matrices for the cascade cameras and shadows, used internally by the renderer.

**light**

The light for which the shadow is being rendered.

**viewCamera**

The camera the scene is rendered with.

**Overrides:** [LightShadow#updateMatrices](LightShadow.md#updateMatrices)

<a id="Source"></a>

## Source

[examples/jsm/lights/SunLightShadow.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lights/SunLightShadow.js)
