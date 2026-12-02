> Three.js r187 · Addons / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LensflareMesh.html.md) · [API online](https://threejs.org/docs/pages/LensflareMesh.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="LensflareMesh"></a>

# LensflareMesh

Creates a simulated lens flare that tracks a light.

Note that this class can only be used with [WebGPURenderer](WebGPURenderer.md). When using [WebGLRenderer](WebGLRenderer.md), use [Lensflare](Lensflare.md).

## Code Example

```js
const light = new THREE.PointLight( 0xffffff, 1.5, 2000 );
const lensflare = new LensflareMesh();
lensflare.addElement( new LensflareElement( textureFlare0, 512, 0 ) );
lensflare.addElement( new LensflareElement( textureFlare1, 512, 0 ) );
lensflare.addElement( new LensflareElement( textureFlare2, 60, 0.6 ) );
light.add( lensflare );
```

<a id="Import"></a>

## Import

LensflareMesh is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LensflareMesh } from 'three/addons/objects/LensflareMesh.js';
```

<a id="Constructor"></a>

## Constructor

### new LensflareMesh()

Constructs a new lensflare mesh.

<a id="Properties"></a>

## Properties

<a id="frustumCulled"></a>

### .frustumCulled : boolean

Overwritten to disable view-frustum culling by default.

Default is `false`.

**Overrides:** [Mesh#frustumCulled](https://threejs.org/docs/pages/Mesh.html#frustumCulled)

<a id="isLensflareMesh"></a>

### .isLensflareMesh : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="renderOrder"></a>

### .renderOrder : number

Overwritten to make sure lensflares a rendered last.

Default is `Infinity`.

**Overrides:** [Mesh#renderOrder](https://threejs.org/docs/pages/Mesh.html#renderOrder)

<a id="Methods"></a>

## Methods

<a id="addElement"></a>

### .addElement( element : LensflareElement )

Adds the given lensflare element to this instance.

**element**

The element to add.

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Mesh#dispose](https://threejs.org/docs/pages/Mesh.html#dispose)

<a id="Source"></a>

## Source

[examples/jsm/objects/LensflareMesh.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/objects/LensflareMesh.js)
