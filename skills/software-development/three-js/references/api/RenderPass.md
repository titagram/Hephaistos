> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RenderPass.html.md) · [API online](https://threejs.org/docs/pages/RenderPass.html)

*Inheritance: Pass →*

<a id="RenderPass"></a>

# RenderPass

This class represents a render pass. It takes a camera and a scene and produces a beauty pass for subsequent post processing effects.

## Code Example

```js
const renderPass = new RenderPass( scene, camera );
composer.addPass( renderPass );
```

<a id="Import"></a>

## Import

RenderPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
```

<a id="Constructor"></a>

## Constructor

### new RenderPass( scene : Scene, camera : Camera, overrideMaterial : Material, clearColor : number | Color | string, clearAlpha : number )

Constructs a new render pass.

**scene**

The scene to render.

**camera**

The camera.

**overrideMaterial**

The override material. If set, this material is used for all objects in the scene.

Default is `null`.

**clearColor**

The clear color of the render pass.

Default is `null`.

**clearAlpha**

The clear alpha of the render pass.

Default is `null`.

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

<a id="clearAlpha"></a>

### .clearAlpha : number

The clear alpha of the render pass.

Default is `null`.

<a id="clearColor"></a>

### .clearColor : number | Color | string

The clear color of the render pass.

Default is `null`.

<a id="clearDepth"></a>

### .clearDepth : boolean

If set to `true`, only the depth can be cleared when `clear` is to `false`.

Default is `false`.

<a id="isRenderPass"></a>

### .isRenderPass : boolean (readonly)

This flag indicates that this pass renders the scene itself.

Default is `true`.

<a id="needsSwap"></a>

### .needsSwap : boolean

Overwritten to disable the swap.

Default is `false`.

**Overrides:** [Pass#needsSwap](Pass.md#needsSwap)

<a id="overrideMaterial"></a>

### .overrideMaterial : Material

The override material. If set, this material is used for all objects in the scene.

Default is `null`.

<a id="scene"></a>

### .scene : Scene

The scene to render.

<a id="Methods"></a>

## Methods

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs a beauty pass with the configured scene and camera.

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

[examples/jsm/postprocessing/RenderPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/RenderPass.js)
