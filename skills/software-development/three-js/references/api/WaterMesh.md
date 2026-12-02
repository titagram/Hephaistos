> Three.js r187 · Addons / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WaterMesh.html.md) · [API online](https://threejs.org/docs/pages/WaterMesh.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="WaterMesh"></a>

# WaterMesh

A basic flat, reflective water effect.

Note that this class can only be used with [WebGPURenderer](WebGPURenderer.md). When using [WebGLRenderer](WebGLRenderer.md), use [Water](Water.md).

References:

*   [Flat mirror for three.js](https://github.com/Slayvin)
*   [An implementation of water shader based on the flat mirror](https://home.adelphi.edu/~stemkoski/)
*   [Water shader explanations in WebGL](http://29a.ch/slides/2012/webglwater/)

<a id="Import"></a>

## Import

WaterMesh is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { WaterMesh } from 'three/addons/objects/WaterMesh.js';
```

<a id="Constructor"></a>

## Constructor

### new WaterMesh( geometry : BufferGeometry, options : WaterMesh~Options )

Constructs a new water mesh.

**geometry**

The water mesh's geometry.

**options**

The configuration options.

<a id="Properties"></a>

## Properties

<a id="alpha"></a>

### .alpha : UniformNode.<float>

The alpha value.

Default is `1`.

<a id="distortionScale"></a>

### .distortionScale : UniformNode.<float>

The distortion scale.

Default is `20`.

<a id="isWaterMesh"></a>

### .isWaterMesh : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="resolutionScale"></a>

### .resolutionScale : number

The effect's resolution scale.

Default is `0.5`.

<a id="size"></a>

### .size : UniformNode.<float>

The size value.

Default is `1`.

<a id="sunColor"></a>

### .sunColor : UniformNode.<color>

The sun color.

Default is `0xffffff`.

<a id="sunDirection"></a>

### .sunDirection : UniformNode.<vec3>

The sun direction.

Default is `(0.70707,0.70707,0.0)`.

<a id="waterColor"></a>

### .waterColor : UniformNode.<color>

The water color.

Default is `0x7f7f7f`.

<a id="waterNormals"></a>

### .waterNormals : TextureNode

The water's normal map.

## Type Definitions

<a id="Options"></a>

### .Options

Constructor options of `WaterMesh`.

**resolutionScale**  
number

The resolution scale.

Default is `0.5`.

**waterNormals**  
[Texture](Texture.md)

The water's normal map.

Default is `null`.

**alpha**  
number

The alpha value.

Default is `1`.

**size**  
number

The size value.

Default is `1`.

**sunColor**  
number | [Color](Color.md) | string

The sun color.

Default is `0xffffff`.

**sunDirection**  
[Vector3](Vector3.md)

The sun direction.

Default is `(0.70707,0.70707,0.0)`.

**waterColor**  
number | [Color](Color.md) | string

The water color.

Default is `0x7F7F7F`.

**distortionScale**  
number

The distortion scale.

Default is `20`.

<a id="Source"></a>

## Source

[examples/jsm/objects/WaterMesh.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/objects/WaterMesh.js)
