> Three.js r187 · Addons / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VertexTangentsHelper.html.md) · [API online](https://threejs.org/docs/pages/VertexTangentsHelper.html)

*Inheritance: EventDispatcher → Object3D → Line → LineSegments →*

<a id="VertexTangentsHelper"></a>

# VertexTangentsHelper

Visualizes an object's vertex tangents.

Requires that tangents have been specified in the geometry as a buffer attribute or have been calculated using [BufferGeometry#computeTangents](BufferGeometry.md#computeTangents).

## Code Example

```js
const helper = new VertexTangentsHelper( mesh, 1, 0xff0000 );
scene.add( helper );
```

<a id="Import"></a>

## Import

VertexTangentsHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { VertexTangentsHelper } from 'three/addons/helpers/VertexTangentsHelper.js';
```

<a id="Constructor"></a>

## Constructor

### new VertexTangentsHelper( object : Object3D, size : number, color : number | Color | string )

Constructs a new vertex tangents helper.

**object**

The object for which to visualize vertex tangents.

**size**

The helper's size.

Default is `1`.

**color**

The helper's color.

Default is `0x00ffff`.

<a id="Properties"></a>

## Properties

<a id="matrixAutoUpdate"></a>

### .matrixAutoUpdate : boolean

Overwritten and set to `false` since the object's world transformation is encoded in the helper's geometry data.

Default is `false`.

**Overrides:** [LineSegments#matrixAutoUpdate](https://threejs.org/docs/pages/LineSegments.html#matrixAutoUpdate)

<a id="object"></a>

### .object : Object3D

The object for which to visualize vertex tangents.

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

[examples/jsm/helpers/VertexTangentsHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/helpers/VertexTangentsHelper.js)
