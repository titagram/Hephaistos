> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GTAOPass.html.md) · [API online](https://threejs.org/docs/pages/GTAOPass.html)

*Inheritance: Pass →*

<a id="GTAOPass"></a>

# GTAOPass

A pass for an GTAO effect.

`GTAOPass` provides better quality than [SSAOPass](SSAOPass.md) but is also more expensive.

## Code Example

```js
const gtaoPass = new GTAOPass( scene, camera, width, height );
gtaoPass.output = GTAOPass.OUTPUT.Denoise;
composer.addPass( gtaoPass );
```

<a id="Import"></a>

## Import

GTAOPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { GTAOPass } from 'three/addons/postprocessing/GTAOPass.js';
```

<a id="Constructor"></a>

## Constructor

### new GTAOPass( scene : Scene, camera : Camera, width : number, height : number, parameters : Object, aoParameters : Object, pdParameters : Object )

Constructs a new GTAO pass.

**scene**

The scene to compute the AO for.

**camera**

The camera.

**width**

The width of the effect.

Default is `512`.

**height**

The height of the effect.

Default is `512`.

**parameters**

The pass parameters.

**aoParameters**

The AO parameters.

**pdParameters**

The denoise parameters.

<a id="Properties"></a>

## Properties

<a id="blendIntensity"></a>

### .blendIntensity : number

The AO blend intensity.

Default is `1`.

<a id="camera"></a>

### .camera : Camera

The camera.

<a id="clear"></a>

### .clear : boolean

Overwritten to perform a clear operation by default.

Default is `true`.

**Overrides:** [Pass#clear](Pass.md#clear)

<a id="gtaoMap"></a>

### .gtaoMap : Texture (readonly)

A texture holding the computed AO.

<a id="height"></a>

### .height : number

The height of the effect.

Default is `512`.

<a id="output"></a>

### .output : number

The output configuration.

Default is `0`.

<a id="pdRadiusExponent"></a>

### .pdRadiusExponent : number

The Poisson Denoise radius exponent.

Default is `2`.

<a id="pdRings"></a>

### .pdRings : number

The number of Poisson Denoise rings.

Default is `2`.

<a id="pdSamples"></a>

### .pdSamples : number

The Poisson Denoise sample count.

Default is `16`.

<a id="scene"></a>

### .scene : Scene

The scene to render the AO for.

<a id="width"></a>

### .width : number

The width of the effect.

Default is `512`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

**Overrides:** [Pass#dispose](Pass.md#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the GTAO pass.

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

<a id="setGBuffer"></a>

### .setGBuffer( depthTexture : DepthTexture, normalTexture : Texture )

Configures the GBuffer of this pass. If no arguments are passed, the pass creates an internal render target for holding depth and normal data. External depth and normal data must use separate textures and remain owned by the caller. If no normal texture is supplied, normals are reconstructed from depth for AO and denoising, and the normal output displays black.

**depthTexture**

The depth texture.

**normalTexture**

The normal texture.

<a id="setSceneClipBox"></a>

### .setSceneClipBox( box : Box3 )

Configures the clip box of the GTAO shader with the given AABB.

**box**

The AABB enclosing the scene that should receive AO. When passing `null`, to clip box is used.

<a id="setSize"></a>

### .setSize( width : number, height : number )

Sets the size of the pass.

**width**

The width to set.

**height**

The height to set.

**Overrides:** [Pass#setSize](Pass.md#setSize)

<a id="updateGtaoMaterial"></a>

### .updateGtaoMaterial( parameters : Object )

Updates the GTAO material from the given parameter object.

**parameters**

The GTAO material parameters.

<a id="updatePdMaterial"></a>

### .updatePdMaterial( parameters : Object )

Updates the Denoise material from the given parameter object.

**parameters**

The denoise parameters.

<a id="Source"></a>

## Source

[examples/jsm/postprocessing/GTAOPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/GTAOPass.js)
