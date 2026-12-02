> Three.js r187 · Addons / Effects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StereoEffect.html.md) · [API online](https://threejs.org/docs/pages/StereoEffect.html)

<a id="StereoEffect"></a>

# StereoEffect

A class that creates an stereo effect.

Note that this class can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), use [StereoPassNode](StereoPassNode.md).

<a id="Import"></a>

## Import

StereoEffect is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { StereoEffect } from 'three/addons/effects/StereoEffect.js';
```

<a id="Constructor"></a>

## Constructor

### new StereoEffect( renderer : WebGLRenderer )

Constructs a new stereo effect.

**renderer**

The renderer.

<a id="Methods"></a>

## Methods

<a id="render"></a>

### .render( scene : Object3D, camera : Camera )

When using this effect, this method should be called instead of the default [WebGLRenderer#render](WebGLRenderer.md#render).

**scene**

The scene to render.

**camera**

The camera.

<a id="setEyeSeparation"></a>

### .setEyeSeparation( eyeSep : number )

Sets the given eye separation.

**eyeSep**

The eye separation to set.

<a id="setSize"></a>

### .setSize( width : number, height : number )

Resizes the effect.

**width**

The width of the effect in logical pixels.

**height**

The height of the effect in logical pixels.

<a id="Source"></a>

## Source

[examples/jsm/effects/StereoEffect.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/effects/StereoEffect.js)
