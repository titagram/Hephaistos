> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SAOPass.html.md) · [API online](https://threejs.org/docs/pages/SAOPass.html)

*Inheritance: Pass →*

<a id="SAOPass"></a>

# SAOPass

A SAO implementation inspired from @bhouston previous SAO work.

`SAOPass` provides better quality than [SSAOPass](SSAOPass.md) but is also more expensive.

## Code Example

```js
const saoPass = new SAOPass( scene, camera );
composer.addPass( saoPass );
```

<a id="Import"></a>

## Import

SAOPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SAOPass } from 'three/addons/postprocessing/SAOPass.js';
```

<a id="Constructor"></a>

## Constructor

### new SAOPass( scene : Scene, camera : Camera, resolution : Vector2 )

Constructs a new SAO pass.

**scene**

The scene to compute the AO for.

**camera**

The camera.

**resolution**

The effect's resolution.

<a id="Properties"></a>

## Properties

<a id="camera"></a>

### .camera : Camera

The camera.

<a id="clear"></a>

### .clear : boolean

Overwritten to perform a clear operation by default.

Default is `true`.

**Overrides:** [Pass#clear](Pass.md#clear)

<a id="needsSwap"></a>

### .needsSwap : boolean

Overwritten to disable the swap.

Default is `false`.

**Overrides:** [Pass#needsSwap](Pass.md#needsSwap)

<a id="params"></a>

### .params : Object

The SAO parameter.

<a id="resolution"></a>

### .resolution : Vector2

The effect's resolution.

Default is `(256,256)`.

<a id="scene"></a>

### .scene : Scene

The scene to render the AO for.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

**Overrides:** [Pass#dispose](Pass.md#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the SAO pass.

**renderer**

The renderer.

**writeBuffer**

The write buffer. This buffer is intended as the rendering destination for the pass.

**readBuffer**

The read buffer. The pass can access the result from the previous pass from this buffer.

**deltaTime**

The delta time in seconds.

**maskActive**

Whether masking is active or not.

**Overrides:** [Pass#render](Pass.md#render)

<a id="setSize"></a>

### .setSize( width : number, height : number )

Sets the size of the pass.

**width**

The width to set.

**height**

The height to set.

**Overrides:** [Pass#setSize](Pass.md#setSize)

<a id="Source"></a>

## Source

[examples/jsm/postprocessing/SAOPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/SAOPass.js)
