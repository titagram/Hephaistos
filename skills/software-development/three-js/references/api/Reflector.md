> Three.js r187 · Addons / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Reflector.html.md) · [API online](https://threejs.org/docs/pages/Reflector.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="Reflector"></a>

# Reflector

Can be used to create a flat, reflective surface like a mirror.

Note that this class can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), use [ReflectorNode](ReflectorNode.md).

## Code Example

```js
const geometry = new THREE.PlaneGeometry( 100, 100 );
const reflector = new Reflector( geometry, {
	clipBias: 0.003,
	textureWidth: window.innerWidth * window.devicePixelRatio,
	textureHeight: window.innerHeight * window.devicePixelRatio,
	color: 0xc1cbcb
} );
scene.add( reflector );
```

<a id="Import"></a>

## Import

Reflector is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { Reflector } from 'three/addons/objects/Reflector.js';
```

<a id="Constructor"></a>

## Constructor

### new Reflector( geometry : BufferGeometry, options : Reflector~Options )

Constructs a new reflector.

**geometry**

The reflector's geometry.

**options**

The configuration options.

<a id="Properties"></a>

## Properties

<a id="forceUpdate"></a>

### .forceUpdate : boolean

Whether to force an update, no matter if the reflector is in view or not.

Default is `false`.

<a id="isReflector"></a>

### .isReflector : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Mesh#dispose](https://threejs.org/docs/pages/Mesh.html#dispose)

<a id="getReflectionCamera"></a>

### .getReflectionCamera( camera : Camera ) : Camera

Returns a reflection camera for the given camera. The reflection camera is used to render the scene from the reflector's view so correct reflections can be produced.

**camera**

The scene's camera.

**Returns:** The corresponding reflection camera.

<a id="getRenderTarget"></a>

### .getRenderTarget() : WebGLRenderTarget

Returns the reflector's internal render target.

**Returns:** The internal render target

## Type Definitions

<a id="Options"></a>

### .Options

Constructor options of `Reflector`.

**color**  
number | [Color](Color.md) | string

The reflector's color.

Default is `0x7F7F7F`.

**textureWidth**  
number

The texture width. A higher value results in more clear reflections but is also more expensive.

Default is `512`.

**textureHeight**  
number

The texture height. A higher value results in more clear reflections but is also more expensive.

Default is `512`.

**clipBias**  
number

The clip bias.

Default is `0`.

**shader**  
Object

Can be used to pass in a custom shader that defines how the reflective view is projected onto the reflector's geometry.

**multisample**  
number

How many samples to use for MSAA. `0` disables MSAA.

Default is `4`.

<a id="Source"></a>

## Source

[examples/jsm/objects/Reflector.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/objects/Reflector.js)
