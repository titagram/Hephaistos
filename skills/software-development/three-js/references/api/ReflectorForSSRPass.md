> Three.js r187 · Addons / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ReflectorForSSRPass.html.md) · [API online](https://threejs.org/docs/pages/ReflectorForSSRPass.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="ReflectorForSSRPass"></a>

# ReflectorForSSRPass

A special version of [Reflector](Reflector.md) for usage with [SSRPass](SSRPass.md).

<a id="Import"></a>

## Import

ReflectorForSSRPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ReflectorForSSRPass } from 'three/addons/objects/ReflectorForSSRPass.js';
```

<a id="Constructor"></a>

## Constructor

### new ReflectorForSSRPass( geometry : BufferGeometry, options : ReflectorForSSRPass~Options )

Constructs a new reflector.

**geometry**

The reflector's geometry.

**options**

The configuration options.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Mesh#dispose](https://threejs.org/docs/pages/Mesh.html#dispose)

<a id="getRenderTarget"></a>

### .getRenderTarget() : WebGLRenderTarget

Returns the reflector's internal render target.

**Returns:** The internal render target

## Type Definitions

<a id="Options"></a>

### .Options

Constructor options of `ReflectorForSSRPass`.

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

**useDepthTexture**  
boolean

Whether to store depth values in a texture or not.

Default is `true`.

**resolution**  
[Vector2](Vector2.md)

Resolution for the Reflector Pass.

<a id="Source"></a>

## Source

[examples/jsm/objects/ReflectorForSSRPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/objects/ReflectorForSSRPass.js)
