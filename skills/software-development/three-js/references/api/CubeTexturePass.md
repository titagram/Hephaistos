> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CubeTexturePass.html.md) · [API online](https://threejs.org/docs/pages/CubeTexturePass.html)

*Inheritance: Pass →*

<a id="CubeTexturePass"></a>

# CubeTexturePass

This pass can be used to render a cube texture over the entire screen.

## Code Example

```js
const cubeMap = new THREE.CubeTextureLoader().load( urls );
const cubeTexturePass = new CubeTexturePass( camera, cubemap );
composer.addPass( cubeTexturePass );
```

<a id="Import"></a>

## Import

CubeTexturePass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { CubeTexturePass } from 'three/addons/postprocessing/CubeTexturePass.js';
```

<a id="Constructor"></a>

## Constructor

### new CubeTexturePass( camera : PerspectiveCamera, tCube : CubeTexture, opacity : number )

Constructs a new cube texture pass.

**camera**

The camera.

**tCube**

The cube texture to render.

**opacity**

The opacity.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="camera"></a>

### .camera : PerspectiveCamera

The camera.

<a id="needsSwap"></a>

### .needsSwap : boolean

Overwritten to disable the swap.

Default is `false`.

**Overrides:** [Pass#needsSwap](Pass.md#needsSwap)

<a id="opacity"></a>

### .opacity : number

The opacity.

Default is `1`.

<a id="tCube"></a>

### .tCube : CubeTexture

The cube texture to render.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

**Overrides:** [Pass#dispose](Pass.md#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the cube texture pass.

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

[examples/jsm/postprocessing/CubeTexturePass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/CubeTexturePass.js)
