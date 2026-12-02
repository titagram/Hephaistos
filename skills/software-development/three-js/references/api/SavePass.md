> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SavePass.html.md) · [API online](https://threejs.org/docs/pages/SavePass.html)

*Inheritance: Pass →*

<a id="SavePass"></a>

# SavePass

A pass that saves the contents of the current read buffer in a render target.

## Code Example

```js
const savePass = new SavePass( customRenderTarget );
composer.addPass( savePass );
```

<a id="Import"></a>

## Import

SavePass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SavePass } from 'three/addons/postprocessing/SavePass.js';
```

<a id="Constructor"></a>

## Constructor

### new SavePass( renderTarget : WebGLRenderTarget )

Constructs a new save pass.

**renderTarget**

The render target for saving the read buffer. If not provided, the pass automatically creates a render target.

<a id="Properties"></a>

## Properties

<a id="material"></a>

### .material : ShaderMaterial

The pass material.

<a id="needsSwap"></a>

### .needsSwap : boolean

Overwritten to disable the swap.

Default is `false`.

**Overrides:** [Pass#needsSwap](Pass.md#needsSwap)

<a id="renderTarget"></a>

### .renderTarget : WebGLRenderTarget

The render target which is used to save the read buffer.

<a id="uniforms"></a>

### .uniforms : Object

The pass uniforms.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

**Overrides:** [Pass#dispose](Pass.md#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the save pass.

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

[examples/jsm/postprocessing/SavePass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/SavePass.js)
