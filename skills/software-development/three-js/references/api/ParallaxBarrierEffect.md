> Three.js r187 · Addons / Effects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ParallaxBarrierEffect.html.md) · [API online](https://threejs.org/docs/pages/ParallaxBarrierEffect.html)

<a id="ParallaxBarrierEffect"></a>

# ParallaxBarrierEffect

A class that creates an parallax barrier effect.

Note that this class can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), use [ParallaxBarrierPassNode](ParallaxBarrierPassNode.md).

<a id="Import"></a>

## Import

ParallaxBarrierEffect is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ParallaxBarrierEffect } from 'three/addons/effects/ParallaxBarrierEffect.js';
```

<a id="Constructor"></a>

## Constructor

### new ParallaxBarrierEffect( renderer : WebGLRenderer )

Constructs a new parallax barrier effect.

**renderer**

The renderer.

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. This method should be called when the effect is no longer required.

<a id="render"></a>

### .render( scene : Object3D, camera : Camera )

When using this effect, this method should be called instead of the default [WebGLRenderer#render](WebGLRenderer.md#render).

**scene**

The scene to render.

**camera**

The camera.

<a id="setSize"></a>

### .setSize( width : number, height : number )

Resizes the effect.

**width**

The width of the effect in logical pixels.

**height**

The height of the effect in logical pixels.

<a id="Source"></a>

## Source

[examples/jsm/effects/ParallaxBarrierEffect.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/effects/ParallaxBarrierEffect.js)
