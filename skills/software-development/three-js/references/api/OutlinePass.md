> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/OutlinePass.html.md) · [API online](https://threejs.org/docs/pages/OutlinePass.html)

*Inheritance: Pass →*

<a id="OutlinePass"></a>

# OutlinePass

A pass for rendering outlines around selected objects.

## Code Example

```js
const resolution = new THREE.Vector2( window.innerWidth, window.innerHeight );
const outlinePass = new OutlinePass( resolution, scene, camera );
composer.addPass( outlinePass );
```

<a id="Import"></a>

## Import

OutlinePass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { OutlinePass } from 'three/addons/postprocessing/OutlinePass.js';
```

<a id="Constructor"></a>

## Constructor

### new OutlinePass( resolution : Vector2, scene : Scene, camera : Camera, selectedObjects : Array.<Object3D> )

Constructs a new outline pass.

**resolution**

The effect's resolution.

**scene**

The scene to render.

**camera**

The camera.

**selectedObjects**

The selected 3D objects that should receive an outline.

<a id="Properties"></a>

## Properties

<a id="downSampleRatio"></a>

### .downSampleRatio : number

The downsample ratio. The effect can be rendered in a much lower resolution than the beauty pass.

Default is `2`.

<a id="edgeGlow"></a>

### .edgeGlow : number

Can be used for an animated glow/pulse effect.

Default is `0`.

<a id="edgeStrength"></a>

### .edgeStrength : number

The edge strength.

Default is `3`.

<a id="edgeThickness"></a>

### .edgeThickness : number

The edge thickness.

Default is `1`.

<a id="hiddenEdgeColor"></a>

### .hiddenEdgeColor : Color

The hidden edge color.

Default is `(0.1,0.04,0.02)`.

<a id="patternTexture"></a>

### .patternTexture : Texture

Can be used to highlight selected 3D objects. Requires to set [OutlinePass#usePatternTexture](#usePatternTexture) to `true`.

Default is `null`.

<a id="pulsePeriod"></a>

### .pulsePeriod : number

The pulse period.

Default is `0`.

<a id="renderCamera"></a>

### .renderCamera : Object

The camera.

<a id="renderScene"></a>

### .renderScene : Object

The scene to render.

<a id="resolution"></a>

### .resolution : Vector2

The effect's resolution.

Default is `(256,256)`.

<a id="selectedObjects"></a>

### .selectedObjects : Array.<Object3D>

The selected 3D objects that should receive an outline.

<a id="usePatternTexture"></a>

### .usePatternTexture : boolean

Whether to use a pattern texture for to highlight selected 3D objects or not.

Default is `false`.

<a id="visibleEdgeColor"></a>

### .visibleEdgeColor : Color

The visible edge color.

Default is `(1,1,1)`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the pass is no longer used in your app.

**Overrides:** [Pass#dispose](Pass.md#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer, writeBuffer : WebGLRenderTarget, readBuffer : WebGLRenderTarget, deltaTime : number, maskActive : boolean )

Performs the Outline pass.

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

[examples/jsm/postprocessing/OutlinePass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/OutlinePass.js)
