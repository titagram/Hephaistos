> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SMAAPass.html.md) · [API online](https://threejs.org/docs/pages/SMAAPass.html)

*Inheritance: Pass →*

<a id="SMAAPass"></a>

# SMAAPass

A pass for applying SMAA. Unlike [FXAAPass](FXAAPass.md), `SMAAPass` operates in `linear-srgb` so this pass must be executed before [OutputPass](OutputPass.md).

## Code Example

```js
const smaaPass = new SMAAPass();
composer.addPass( smaaPass );
```

<a id="Import"></a>

## Import

SMAAPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SMAAPass } from 'three/addons/postprocessing/SMAAPass.js';
```

<a id="Constructor"></a>

## Constructor

### new SMAAPass()

Constructs a new SMAA pass.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

**Overrides:** [Pass#dispose](Pass.md#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the SMAA pass.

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

[examples/jsm/postprocessing/SMAAPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/SMAAPass.js)
