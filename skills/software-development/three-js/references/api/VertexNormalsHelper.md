> Three.js r187 · Addons / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VertexNormalsHelper.html.md) · [API online](https://threejs.org/docs/pages/VertexNormalsHelper.html)

*Inheritance: EventDispatcher → Object3D → Line → LineSegments →*

<a id="VertexNormalsHelper"></a>

# VertexNormalsHelper

Visualizes an object's vertex normals.

Requires that normals have been specified in the geometry as a buffer attribute or have been calculated using [BufferGeometry#computeVertexNormals](BufferGeometry.md#computeVertexNormals).

## Code Example

```js
const geometry = new THREE.BoxGeometry( 10, 10, 10, 2, 2, 2 );
const material = new THREE.MeshStandardMaterial();
const mesh = new THREE.Mesh( geometry, material );
scene.add( mesh );
const helper = new VertexNormalsHelper( mesh, 1, 0xff0000 );
scene.add( helper );
```

<a id="Import"></a>

## Import

VertexNormalsHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { VertexNormalsHelper } from 'three/addons/helpers/VertexNormalsHelper.js';
```

<a id="Constructor"></a>

## Constructor

### new VertexNormalsHelper( object : Object3D, size : number, color : number | Color | string )

Constructs a new vertex normals helper.

**object**

The object for which to visualize vertex normals.

**size**

The helper's size.

Default is `1`.

**color**

The helper's color.

Default is `0xff0000`.

<a id="Properties"></a>

## Properties

<a id="isVertexNormalsHelper"></a>

### .isVertexNormalsHelper : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="matrixAutoUpdate"></a>

### .matrixAutoUpdate : boolean

Overwritten and set to `false` since the object's world transformation is encoded in the helper's geometry data.

Default is `false`.

**Overrides:** [LineSegments#matrixAutoUpdate](https://threejs.org/docs/pages/LineSegments.html#matrixAutoUpdate)

<a id="object"></a>

### .object : Object3D

The object for which to visualize vertex normals.

<a id="size"></a>

### .size : number

The helper's size.

Default is `1`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [LineSegments#dispose](https://threejs.org/docs/pages/LineSegments.html#dispose)

### .update()

Updates the vertex normals preview based on the object's world transform.

<a id="Source"></a>

## Source

[examples/jsm/helpers/VertexNormalsHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/helpers/VertexNormalsHelper.js)
