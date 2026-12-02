> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SSAARenderPass.html.md) · [API online](https://threejs.org/docs/pages/SSAARenderPass.html)

*Inheritance: Pass →*

<a id="SSAARenderPass"></a>

# SSAARenderPass

Supersample Anti-Aliasing Render Pass.

This manual approach to SSAA re-renders the scene ones for each sample with camera jitter and accumulates the results.

## Code Example

```js
const ssaaRenderPass = new SSAARenderPass( scene, camera );
ssaaRenderPass.sampleLevel = 3;
composer.addPass( ssaaRenderPass );
```

<a id="Import"></a>

## Import

SSAARenderPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SSAARenderPass } from 'three/addons/postprocessing/SSAARenderPass.js';
```

<a id="Constructor"></a>

## Constructor

### new SSAARenderPass( scene : Scene, camera : Camera, clearColor : number | Color | string, clearAlpha : number )

Constructs a new SSAA render pass.

**scene**

The scene to render.

**camera**

The camera.

**clearColor**

The clear color of the render pass.

Default is `0x000000`.

**clearAlpha**

The clear alpha of the render pass.

Default is `0`.

<a id="Properties"></a>

## Properties

<a id="camera"></a>

### .camera : Camera

The camera.

<a id="clearAlpha"></a>

### .clearAlpha : number

The clear alpha of the render pass.

Default is `0`.

<a id="clearColor"></a>

### .clearColor : number | Color | string

The clear color of the render pass.

Default is `0x000000`.

<a id="sampleLevel"></a>

### .sampleLevel : number

The sample level. Specified as n, where the number of samples is 2^n, so sampleLevel = 4, is 2^4 samples, 16.

Default is `4`.

<a id="scene"></a>

### .scene : Scene

The scene to render.

<a id="stencilBuffer"></a>

### .stencilBuffer : boolean

Whether to use a stencil buffer or not. This property can't be changed after the first render.

Default is `false`.

<a id="unbiased"></a>

### .unbiased : boolean

Whether the pass should be unbiased or not. This property has the most visible effect when rendering to a RGBA8 buffer because it mitigates rounding errors. By default RGBA16F is used.

Default is `true`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

**Overrides:** [Pass#dispose](Pass.md#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the SSAA render pass.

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

[examples/jsm/postprocessing/SSAARenderPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/SSAARenderPass.js)
