> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BloomPass.html.md) · [API online](https://threejs.org/docs/pages/BloomPass.html)

*Inheritance: Pass →*

<a id="BloomPass"></a>

# BloomPass

A pass for a basic Bloom effect.

[UnrealBloomPass](UnrealBloomPass.md) produces a more advanced Bloom but is also more expensive.

## Code Example

```js
const effectBloom = new BloomPass( 0.75 );
composer.addPass( effectBloom );
```

<a id="Import"></a>

## Import

BloomPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { BloomPass } from 'three/addons/postprocessing/BloomPass.js';
```

<a id="Constructor"></a>

## Constructor

### new BloomPass( strength : number, kernelSize : number, sigma : number )

Constructs a new Bloom pass.

**strength**

The Bloom strength.

Default is `1`.

**kernelSize**

The kernel size.

Default is `25`.

**sigma**

The sigma.

Default is `4`.

<a id="Properties"></a>

## Properties

<a id="combineUniforms"></a>

### .combineUniforms : Object

The combine pass uniforms.

<a id="convolutionUniforms"></a>

### .convolutionUniforms : Object

The convolution pass uniforms.

<a id="materialCombine"></a>

### .materialCombine : ShaderMaterial

The combine pass material.

<a id="materialConvolution"></a>

### .materialConvolution : ShaderMaterial

The convolution pass material.

<a id="needsSwap"></a>

### .needsSwap : boolean

Overwritten to disable the swap.

Default is `false`.

**Overrides:** [Pass#needsSwap](Pass.md#needsSwap)

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

**Overrides:** [Pass#dispose](Pass.md#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the Bloom pass.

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

[examples/jsm/postprocessing/BloomPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/BloomPass.js)
