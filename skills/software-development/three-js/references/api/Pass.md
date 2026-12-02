> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Pass.html.md) · [API online](https://threejs.org/docs/pages/Pass.html)

<a id="Pass"></a>

# Pass

Abstract base class for all post processing passes.

This module is only relevant for post processing with [WebGLRenderer](WebGLRenderer.md).

<a id="Import"></a>

## Import

Pass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { Pass } from 'three/addons/postprocessing/Pass.js';
```

<a id="Constructor"></a>

## Constructor

### new Pass() (abstract)

Constructs a new pass.

<a id="Properties"></a>

## Properties

<a id="clear"></a>

### .clear : boolean

If set to `true`, the pass clears its buffer before rendering

Default is `false`.

<a id="enabled"></a>

### .enabled : boolean

If set to `true`, the pass is processed by the composer.

Default is `true`.

<a id="isPass"></a>

### .isPass : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="needsSwap"></a>

### .needsSwap : boolean

If set to `true`, the pass indicates to swap read and write buffer after rendering.

Default is `true`.

<a id="renderToScreen"></a>

### .renderToScreen : boolean

If set to `true`, the result of the pass is rendered to screen. The last pass in the composers pass chain gets automatically rendered to screen, no matter how this property is configured.

Default is `false`.

<a id="Methods"></a>

## Methods

<a id="dispose"></a>

### .dispose() (abstract)

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean ) (abstract)

This method holds the render logic of a pass. It must be implemented in all derived classes.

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

<a id="setSize"></a>

### .setSize( width : number, height : number ) (abstract)

Sets the size of the pass.

**width**

The width to set.

**height**

The height to set.

<a id="Source"></a>

## Source

[examples/jsm/postprocessing/Pass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/Pass.js)
