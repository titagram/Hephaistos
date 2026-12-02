> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ClearPass.html.md) · [API online](https://threejs.org/docs/pages/ClearPass.html)

*Inheritance: Pass →*

<a id="ClearPass"></a>

# ClearPass

This class can be used to force a clear operation for the current read or default framebuffer (when rendering to screen).

## Code Example

```js
const clearPass = new ClearPass();
composer.addPass( clearPass );
```

<a id="Import"></a>

## Import

ClearPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ClearPass } from 'three/addons/postprocessing/ClearPass.js';
```

<a id="Constructor"></a>

## Constructor

### new ClearPass( clearColor : number | Color | string, clearAlpha : number )

Constructs a new clear pass.

**clearColor**

The clear color.

Default is `0x000000`.

**clearAlpha**

The clear alpha.

Default is `0`.

<a id="Properties"></a>

## Properties

<a id="clearAlpha"></a>

### .clearAlpha : number

The clear alpha.

Default is `0`.

<a id="clearColor"></a>

### .clearColor : number | Color | string

The clear color.

Default is `0x000000`.

<a id="needsSwap"></a>

### .needsSwap : boolean

Overwritten to disable the swap.

Default is `false`.

**Overrides:** [Pass#needsSwap](Pass.md#needsSwap)

<a id="Methods"></a>

## Methods

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the clear operation. This affects the current read or the default framebuffer.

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

<a id="Source"></a>

## Source

[examples/jsm/postprocessing/ClearPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/ClearPass.js)
