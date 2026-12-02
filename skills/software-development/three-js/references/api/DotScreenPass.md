> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DotScreenPass.html.md) · [API online](https://threejs.org/docs/pages/DotScreenPass.html)

*Inheritance: Pass →*

<a id="DotScreenPass"></a>

# DotScreenPass

Pass for creating a dot-screen effect.

## Code Example

```js
const pass = new DotScreenPass( new THREE.Vector2( 0, 0 ), 0.5, 0.8 );
composer.addPass( pass );
```

<a id="Import"></a>

## Import

DotScreenPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { DotScreenPass } from 'three/addons/postprocessing/DotScreenPass.js';
```

<a id="Constructor"></a>

## Constructor

### new DotScreenPass( center : Vector2, angle : number, scale : number )

Constructs a new dot screen pass.

**center**

The center point.

**angle**

The rotation of the effect in radians.

**scale**

The scale of the effect. A higher value means smaller dots.

<a id="Properties"></a>

## Properties

<a id="material"></a>

### .material : ShaderMaterial

The pass material.

<a id="uniforms"></a>

### .uniforms : Object

The pass uniforms. Use this object if you want to update the `center`, `angle` or `scale` values at runtime.

```js
pass.uniforms.center.value.copy( center );
pass.uniforms.angle.value = 0;
pass.uniforms.scale.value = 0.5;
```

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

**Overrides:** [Pass#dispose](Pass.md#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the dot screen pass.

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

[examples/jsm/postprocessing/DotScreenPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/DotScreenPass.js)
