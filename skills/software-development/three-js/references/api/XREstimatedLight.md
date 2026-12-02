> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/XREstimatedLight.html.md) · [API online](https://threejs.org/docs/pages/XREstimatedLight.html)

*Inheritance: EventDispatcher → Object3D → Group →*

<a id="XREstimatedLight"></a>

# XREstimatedLight

This class can be used to represent the environmental light of a XR session. It relies on the WebXR Lighting Estimation API.

<a id="Import"></a>

## Import

XREstimatedLight is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { XREstimatedLight } from 'three/addons/webxr/XREstimatedLight.js';
```

<a id="Constructor"></a>

## Constructor

### new XREstimatedLight( renderer : WebGLRenderer, environmentEstimation : boolean )

Constructs a new light.

**renderer**

The renderer.

**environmentEstimation**

Whether to use environment estimation or not.

Default is `true`.

<a id="Classes"></a>

## Classes

[XREstimatedLight](XREstimatedLight.md)

<a id="Properties"></a>

## Properties

<a id="directionalLight"></a>

### .directionalLight : DirectionalLight

Represents the primary light from the XR environment.

<a id="environment"></a>

### .environment : Texture

Will be set to a cube map in the SessionLightProbe if environment estimation is available and requested.

Default is `null`.

<a id="lightProbe"></a>

### .lightProbe : LightProbe

The light probe that represents the estimated light.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Group#dispose](https://threejs.org/docs/pages/Group.html#dispose)

<a id="Source"></a>

## Source

[examples/jsm/webxr/XREstimatedLight.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/XREstimatedLight.js)
