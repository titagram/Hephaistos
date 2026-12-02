> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RenderPixelatedPass.html.md) · [API online](https://threejs.org/docs/pages/RenderPixelatedPass.html)

*Inheritance: Pass →*

<a id="RenderPixelatedPass"></a>

# RenderPixelatedPass

A special type of render pass that produces a pixelated beauty pass.

## Code Example

```js
const renderPixelatedPass = new RenderPixelatedPass( 6, scene, camera );
composer.addPass( renderPixelatedPass );
```

<a id="Import"></a>

## Import

RenderPixelatedPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { RenderPixelatedPass } from 'three/addons/postprocessing/RenderPixelatedPass.js';
```

<a id="Constructor"></a>

## Constructor

### new RenderPixelatedPass( pixelSize : number, scene : Scene, camera : Camera, options : Object )

Constructs a new render pixelated pass.

**pixelSize**

The effect's pixel size.

**scene**

The scene to render.

**camera**

The camera.

**options**

The pass options.

<a id="Properties"></a>

## Properties

<a id="camera"></a>

### .camera : Camera

The camera.

<a id="depthEdgeStrength"></a>

### .depthEdgeStrength : number

The normal edge strength.

Default is `0.4`.

<a id="normalEdgeStrength"></a>

### .normalEdgeStrength : number

The normal edge strength.

Default is `0.3`.

<a id="pixelSize"></a>

### .pixelSize : number

The effect's pixel size.

<a id="pixelatedMaterial"></a>

### .pixelatedMaterial : ShaderMaterial

The pixelated material.

<a id="scene"></a>

### .scene : Scene

The scene to render.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

**Overrides:** [Pass#dispose](Pass.md#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the pixelation pass.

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

<a id="setPixelSize"></a>

### .setPixelSize( pixelSize : number )

Sets the effect's pixel size.

**pixelSize**

The pixel size to set.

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

[examples/jsm/postprocessing/RenderPixelatedPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/RenderPixelatedPass.js)
