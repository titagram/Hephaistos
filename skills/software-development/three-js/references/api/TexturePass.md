> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TexturePass.html.md) · [API online](https://threejs.org/docs/pages/TexturePass.html)

*Inheritance: Pass →*

<a id="TexturePass"></a>

# TexturePass

This pass can be used to render a texture over the entire screen.

## Code Example

```js
const texture = new THREE.TextureLoader().load( 'textures/2294472375_24a3b8ef46_o.jpg' );
texture.colorSpace = THREE.SRGBColorSpace;
const texturePass = new TexturePass( texture );
composer.addPass( texturePass );
```

<a id="Import"></a>

## Import

TexturePass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TexturePass } from 'three/addons/postprocessing/TexturePass.js';
```

<a id="Constructor"></a>

## Constructor

### new TexturePass( map : Texture, opacity : number )

Constructs a new texture pass.

**map**

The texture to render.

**opacity**

The opacity.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="map"></a>

### .map : Texture

The texture to render.

<a id="material"></a>

### .material : ShaderMaterial

The pass material.

<a id="needsSwap"></a>

### .needsSwap : boolean

Overwritten to disable the swap.

Default is `false`.

**Overrides:** [Pass#needsSwap](Pass.md#needsSwap)

<a id="opacity"></a>

### .opacity : number

The opacity.

Default is `1`.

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

Performs the texture pass.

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

[examples/jsm/postprocessing/TexturePass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/TexturePass.js)
