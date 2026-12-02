> Three.js r187 · Addons / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GaussianSplat.html.md) · [API online](https://threejs.org/docs/pages/GaussianSplat.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="GaussianSplat"></a>

# GaussianSplat

A minimal renderer for 3D Gaussian splat geometry.

Note that this class can only be used with [WebGPURenderer](WebGPURenderer.md). The `forceWebGL` fallback of [WebGPURenderer](WebGPURenderer.md) is supported, but [WebGLRenderer](WebGLRenderer.md) is not. Import maps or package exports must resolve both `three/webgpu` and `three/tsl`.

## Code Example

```js
const splats = new GaussianSplat( geometry );
scene.add( splats );
```

<a id="Import"></a>

## Import

GaussianSplat is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { GaussianSplat } from 'three/addons/objects/GaussianSplat.js';
```

<a id="Constructor"></a>

## Constructor

### new GaussianSplat( splatGeometry : BufferGeometry, options : Object )

Constructs a new Gaussian splat mesh.

**splatGeometry**

The splat geometry to render. Higher-order spherical harmonics attributes must use packed `Uint32Array` words from [createGaussianSplatGeometry](global.md#createGaussianSplatGeometry) (`SH_BAND_WORDS[ degree ]` words per splat, four clamped-byte coefficients per word).

**options**

Options.

**autoSort**

Whether to sort automatically in `onBeforeRender`.

Default is `true`.

<a id="Properties"></a>

## Properties

<a id="autoSort"></a>

### .autoSort : boolean

Whether to sort automatically in `onBeforeRender`.

<a id="boundingBox"></a>

### .boundingBox : Box3

The bounding box of the splats. Can be computed via [GaussianSplat#computeBoundingBox](#computeBoundingBox).

Default is `null`.

<a id="boundingSphere"></a>

### .boundingSphere : Sphere

The bounding sphere of the splats. Can be computed via [GaussianSplat#computeBoundingSphere](#computeBoundingSphere).

Default is `null`.

<a id="isGaussianSplat"></a>

### .isGaussianSplat : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="splatGeometry"></a>

### .splatGeometry : BufferGeometry

The source splat geometry.

<a id="Methods"></a>

## Methods

<a id="computeBoundingBox"></a>

### .computeBoundingBox()

Computes the bounding box of the splats, updating [GaussianSplat#boundingBox](#boundingBox).

Each splat is expanded by its own extent rather than treated as a point, so the bounds cover what is drawn.

<a id="computeBoundingSphere"></a>

### .computeBoundingSphere()

Computes the bounding sphere of the splats, updating [GaussianSplat#boundingSphere](#boundingSphere).

Each splat is expanded by its own extent rather than treated as a point, so the bounds cover what is drawn.

<a id="raycast"></a>

### .raycast( raycaster : Raycaster, intersects : Array.<Object> )

Computes intersection points between a casted ray and the splats.

**raycaster**

The raycaster.

**intersects**

The target array that holds the intersection points.

**Overrides:** [Mesh#raycast](Mesh.md#raycast)

<a id="updateSort"></a>

### .updateSort( renderer : Renderer, camera : Camera ) : boolean

Updates the draw order if the camera or mesh orientation has changed enough to need a new sort.

**renderer**

The renderer.

**camera**

The camera used for rendering.

**Returns:** Whether a sort was dispatched this call.

<a id="updateSphericalHarmonics"></a>

### .updateSphericalHarmonics( renderer : Renderer, camera : Camera ) : boolean

Updates the view-dependent spherical harmonics colors if the camera or mesh transform has changed.

**renderer**

The renderer.

**camera**

The camera used for rendering.

**Returns:** Whether a compute pass was dispatched this call.

<a id="Source"></a>

## Source

[examples/jsm/objects/GaussianSplat.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/objects/GaussianSplat.js)
