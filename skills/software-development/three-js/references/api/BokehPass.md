> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BokehPass.html.md) · [API online](https://threejs.org/docs/pages/BokehPass.html)

*Inheritance: Pass →*

<a id="BokehPass"></a>

# BokehPass

Pass for creating depth of field (DOF) effect.

## Code Example

```js
const bokehPass = new BokehPass( scene, camera, {
	focus: 500,
	aperture: 5,
	maxblur: 0.01
} );
composer.addPass( bokehPass );
```

<a id="Import"></a>

## Import

BokehPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { BokehPass } from 'three/addons/postprocessing/BokehPass.js';
```

<a id="Constructor"></a>

## Constructor

### new BokehPass( scene : Scene, camera : Camera, params : BokehPass~Options )

Constructs a new Bokeh pass.

**scene**

The scene to render the DOF for.

**camera**

The camera.

**params**

The pass options.

<a id="Properties"></a>

## Properties

<a id="camera"></a>

### .camera : Camera

The camera.

<a id="materialBokeh"></a>

### .materialBokeh : ShaderMaterial

The pass bokeh material.

<a id="scene"></a>

### .scene : Scene

The scene to render the DOF for.

<a id="uniforms"></a>

### .uniforms : Object

The pass uniforms. Use this object if you want to update the `focus`, `aperture` or `maxblur` values at runtime.

```js
pass.uniforms.focus.value = focus;
pass.uniforms.aperture.value = aperture;
pass.uniforms.maxblur.value = maxblur;
```

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

**Overrides:** [Pass#dispose](Pass.md#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the Bokeh pass.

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

Constructor options of `BokehPass`.

**focus**  
number

Defines the effect's focus which is the distance along the camera's look direction in world units.

Default is `1`.

**aperture**  
number

Defines the effect's aperture.

Default is `0.025`.

**maxblur**  
number

Defines the effect's maximum blur.

Default is `1`.

<a id="Source"></a>

## Source

[examples/jsm/postprocessing/BokehPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/BokehPass.js)
