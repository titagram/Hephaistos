> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SSAOPass.html.md) · [API online](https://threejs.org/docs/pages/SSAOPass.html)

*Inheritance: Pass →*

<a id="SSAOPass"></a>

# SSAOPass

A pass for a basic SSAO effect.

[SAOPass](SAOPass.md) and GTAPass produce a more advanced AO but are also more expensive.

## Code Example

```js
const ssaoPass = new SSAOPass( scene, camera, width, height );
composer.addPass( ssaoPass );
```

<a id="Import"></a>

## Import

SSAOPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SSAOPass } from 'three/addons/postprocessing/SSAOPass.js';
```

<a id="Constructor"></a>

## Constructor

### new SSAOPass( scene : Scene, camera : Camera, width : number, height : number, kernelSize : number )

Constructs a new SSAO pass.

**scene**

The scene to compute the AO for.

**camera**

The camera.

**width**

The width of the effect.

Default is `512`.

**height**

The height of the effect.

Default is `512`.

**kernelSize**

The kernel size.

Default is `32`.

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

<a id="height"></a>

### .height : number

The height of the effect.

Default is `512`.

<a id="kernelRadius"></a>

### .kernelRadius : number

The kernel radius controls how wide the AO spreads.

Default is `8`.

<a id="maxDistance"></a>

### .maxDistance : number

Defines the maximum distance that should be affected by the AO.

Default is `0.1`.

<a id="minDistance"></a>

### .minDistance : number

Defines the minimum distance that should be affected by the AO.

Default is `0.005`.

<a id="needsSwap"></a>

### .needsSwap : boolean

Overwritten to disable the swap.

Default is `false`.

**Overrides:** [Pass#needsSwap](Pass.md#needsSwap)

<a id="output"></a>

### .output : number

The output configuration.

Default is `0`.

<a id="scene"></a>

### .scene : Scene

The scene to render the AO for.

<a id="width"></a>

### .width : number

The width of the effect.

Default is `512`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

**Overrides:** [Pass#dispose](Pass.md#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the SSAO pass.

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

[examples/jsm/postprocessing/SSAOPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/SSAOPass.js)
