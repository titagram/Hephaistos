> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GlitchPass.html.md) · [API online](https://threejs.org/docs/pages/GlitchPass.html)

*Inheritance: Pass →*

<a id="GlitchPass"></a>

# GlitchPass

Pass for creating a glitch effect.

## Code Example

```js
const glitchPass = new GlitchPass();
composer.addPass( glitchPass );
```

<a id="Import"></a>

## Import

GlitchPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { GlitchPass } from 'three/addons/postprocessing/GlitchPass.js';
```

<a id="Constructor"></a>

## Constructor

### new GlitchPass( dt_size : number )

Constructs a new glitch pass.

**dt\_size**

The size of the displacement texture for digital glitch squares.

Default is `64`.

<a id="Properties"></a>

## Properties

<a id="goWild"></a>

### .goWild : boolean

Whether to noticeably increase the effect intensity or not.

Default is `false`.

<a id="material"></a>

### .material : ShaderMaterial

The pass material.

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

Performs the glitch pass.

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

[examples/jsm/postprocessing/GlitchPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/GlitchPass.js)
