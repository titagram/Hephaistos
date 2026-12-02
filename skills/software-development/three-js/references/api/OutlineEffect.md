> Three.js r187 · Addons / Effects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/OutlineEffect.html.md) · [API online](https://threejs.org/docs/pages/OutlineEffect.html)

<a id="OutlineEffect"></a>

# OutlineEffect

An outline effect for toon shaders.

Note that this class can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), use [ToonOutlinePassNode](ToonOutlinePassNode.md).

## Code Example

```js
const effect = new OutlineEffect( renderer );
function render() {
	effect.render( scene, camera );
}
```

<a id="Import"></a>

## Import

OutlineEffect is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { OutlineEffect } from 'three/addons/effects/OutlineEffect.js';
```

<a id="Constructor"></a>

## Constructor

### new OutlineEffect( renderer : WebGLRenderer, parameters : OutlineEffect~Options )

Constructs a new outline effect.

**renderer**

The renderer.

**parameters**

The configuration parameter.

<a id="Methods"></a>

## Methods

<a id="render"></a>

### .render( scene : Object3D, camera : Camera )

When using this effect, this method should be called instead of the default [WebGLRenderer#render](WebGLRenderer.md#render).

**scene**

The scene to render.

**camera**

The camera.

<a id="renderOutline"></a>

### .renderOutline( scene : Object3D, camera : Camera )

This method can be used to render outlines in VR.

```js
const effect = new OutlineEffect( renderer );
let renderingOutline = false;
scene.onAfterRender = function () {
	if ( renderingOutline ) return;
	renderingOutline = true;
	effect.renderOutline( scene, camera );
	renderingOutline = false;
};
function render() {
	renderer.render( scene, camera );
}
```

**scene**

The scene to render.

**camera**

The camera.

<a id="setSize"></a>

### .setSize( width : number, height : number )

Resizes the effect.

**width**

The width of the effect in logical pixels.

**height**

The height of the effect in logical pixels.

## Type Definitions

<a id="Options"></a>

### .Options

This type represents configuration settings of `OutlineEffect`.

**defaultThickness**  
number

The outline thickness.

Default is `0.003`.

**defaultColor**  
Array.<number>

The outline color.

Default is `[0,0,0]`.

**defaultAlpha**  
number

The outline alpha value.

Default is `1`.

**defaultKeepAlive**  
boolean

Whether to keep alive cached internal materials or not.

Default is `false`.

<a id="Source"></a>

## Source

[examples/jsm/effects/OutlineEffect.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/effects/OutlineEffect.js)
