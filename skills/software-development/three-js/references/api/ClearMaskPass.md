> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ClearMaskPass.html.md) · [API online](https://threejs.org/docs/pages/ClearMaskPass.html)

*Inheritance: Pass →*

<a id="ClearMaskPass"></a>

# ClearMaskPass

This pass can be used to clear a mask previously defined with [MaskPass](MaskPass.md).

## Code Example

```js
const clearPass = new ClearMaskPass();
composer.addPass( clearPass );
```

<a id="Constructor"></a>

## Constructor

### new ClearMaskPass()

Constructs a new clear mask pass.

<a id="Properties"></a>

## Properties

<a id="needsSwap"></a>

### .needsSwap : boolean

Overwritten to disable the swap.

Default is `false`.

**Overrides:** [Pass#needsSwap](Pass.md#needsSwap)

<a id="Methods"></a>

## Methods

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the clear of the currently defined mask.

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

[examples/jsm/postprocessing/MaskPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/MaskPass.js)
