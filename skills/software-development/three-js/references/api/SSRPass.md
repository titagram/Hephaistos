> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SSRPass.html.md) · [API online](https://threejs.org/docs/pages/SSRPass.html)

*Inheritance: Pass →*

<a id="SSRPass"></a>

# SSRPass

A pass for a basic SSR effect.

## Code Example

```js
const ssrPass = new SSRPass( {
	renderer,
	scene,
	camera,
	width: innerWidth,
	height: innerHeight
} );
composer.addPass( ssrPass );
```

<a id="Import"></a>

## Import

SSRPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SSRPass } from 'three/addons/postprocessing/SSRPass.js';
```

<a id="Constructor"></a>

## Constructor

### new SSRPass( options : SSRPass~Options )

Constructs a new SSR pass.

**options**

The pass options.

<a id="Properties"></a>

## Properties

<a id="blur"></a>

### .blur : boolean

Whether to blur reflections or not.

Default is `true`.

<a id="bouncing"></a>

### .bouncing : boolean

Whether bouncing is enabled or not.

Default is `false`.

<a id="camera"></a>

### .camera : Camera

The camera.

<a id="clear"></a>

### .clear : boolean

Overwritten to perform a clear operation by default.

Default is `true`.

**Overrides:** [Pass#clear](Pass.md#clear)

<a id="distanceAttenuation"></a>

### .distanceAttenuation : boolean

Whether to use distance attenuation or not.

Default is `true`.

<a id="fresnel"></a>

### .fresnel : boolean

Whether to use fresnel or not.

Default is `true`.

<a id="groundReflector"></a>

### .groundReflector : ReflectorForSSRPass

The ground reflector.

Default is `0`.

<a id="height"></a>

### .height : number

The height of the effect.

Default is `512`.

<a id="infiniteThick"></a>

### .infiniteThick : boolean

Whether to use infinite thickness or not.

Default is `false`.

<a id="maxDistance"></a>

### .maxDistance : number

Controls how far a fragment can reflect.

Default is `180`.

<a id="opacity"></a>

### .opacity : number

The opacity.

Default is `0.5`.

<a id="output"></a>

### .output : number

The output configuration.

Default is `0`.

<a id="renderer"></a>

### .renderer : WebGLRenderer

The renderer.

<a id="resolutionScale"></a>

### .resolutionScale : number

The resolution scale. Valid values are in the range `[0,1]`. `1` means best quality but also results in more computational overhead. Setting to `0.5` means the effect is computed in half-resolution.

Default is `1`.

<a id="scene"></a>

### .scene : Scene

The scene to render.

<a id="selective"></a>

### .selective : boolean

Whether the pass is selective or not.

Default is `false`.

<a id="selects"></a>

### .selects : Array.<Object3D>

Which 3D objects should be affected by SSR. If not set, the entire scene is affected.

Default is `null`.

<a id="thickness"></a>

### .thickness : number

Controls the cutoff between what counts as a possible reflection hit and what does not.

Default is `.018`.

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

Performs the SSR pass.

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

## Type Definitions

<a id="Options"></a>

### .Options

Constructor options of `SSRPass`.

**renderer**  
[WebGLRenderer](WebGLRenderer.md)

The renderer.

**scene**  
[Scene](Scene.md)

The scene to render.

**camera**  
[Camera](Camera.md)

The camera.

**width**  
number

The width of the effect.

Default is `512`.

**height**  
number

The width of the effect.

Default is `512`.

**selects**  
Array.<[Object3D](Object3D.md)\>

Which 3D objects should be affected by SSR. If not set, the entire scene is affected.

Default is `null`.

**bouncing**  
boolean

Whether bouncing is enabled or not.

Default is `false`.

**groundReflector**  
[ReflectorForSSRPass](ReflectorForSSRPass.md)

A ground reflector.

Default is `null`.

<a id="Source"></a>

## Source

[examples/jsm/postprocessing/SSRPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/SSRPass.js)
