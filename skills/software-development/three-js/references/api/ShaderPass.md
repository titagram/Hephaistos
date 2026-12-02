> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ShaderPass.html.md) · [API online](https://threejs.org/docs/pages/ShaderPass.html)

*Inheritance: Pass →*

<a id="ShaderPass"></a>

# ShaderPass

This pass can be used to create a post processing effect with a raw GLSL shader object. Useful for implementing custom effects.

## Code Example

```js
const fxaaPass = new ShaderPass( FXAAShader );
composer.addPass( fxaaPass );
```

<a id="Import"></a>

## Import

ShaderPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ShaderPass } from 'three/addons/postprocessing/ShaderPass.js';
```

<a id="Constructor"></a>

## Constructor

### new ShaderPass( shader : Object | ShaderMaterial, textureID : string )

Constructs a new shader pass.

**shader**

A shader object holding vertex and fragment shader as well as defines and uniforms. It's also valid to pass a custom shader material.

**textureID**

The name of the texture uniform that should sample the read buffer.

Default is `'tDiffuse'`.

<a id="Properties"></a>

## Properties

<a id="material"></a>

### .material : ShaderMaterial

The pass material.

<a id="textureID"></a>

### .textureID : string

The name of the texture uniform that should sample the read buffer.

Default is `'tDiffuse'`.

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

Performs the shader pass.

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

[examples/jsm/postprocessing/ShaderPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/ShaderPass.js)
