> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MaskPass.html.md) · [API online](https://threejs.org/docs/pages/MaskPass.html)

*Inheritance: Pass →*

<a id="MaskPass"></a>

# MaskPass

This pass can be used to define a mask during post processing. Meaning only areas of subsequent post processing are affected which lie in the masking area of this pass. Internally, the masking is implemented with the stencil buffer.

## Code Example

```js
const maskPass = new MaskPass( scene, camera );
composer.addPass( maskPass );
```

<a id="Import"></a>

## Import

MaskPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { MaskPass } from 'three/addons/postprocessing/MaskPass.js';
```

<a id="Constructor"></a>

## Constructor

### new MaskPass( scene : Scene, camera : Camera )

Constructs a new mask pass.

**scene**

The 3D objects in this scene will define the mask.

**camera**

The camera.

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

<a id="inverse"></a>

### .inverse : boolean

Whether to inverse the mask or not.

Default is `false`.

<a id="needsSwap"></a>

### .needsSwap : boolean

Overwritten to disable the swap.

Default is `false`.

**Overrides:** [Pass#needsSwap](Pass.md#needsSwap)

<a id="scene"></a>

### .scene : Scene

The scene that defines the mask.

<a id="Methods"></a>

## Methods

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs a mask pass with the configured scene and camera.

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
