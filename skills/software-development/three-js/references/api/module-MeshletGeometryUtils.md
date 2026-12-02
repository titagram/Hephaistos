> Three.js r187 · Addons / Utils · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-MeshletGeometryUtils.html.md) · [API online](https://threejs.org/docs/pages/module-MeshletGeometryUtils.html)

<a id="MeshletGeometryUtils"></a>

# MeshletGeometryUtils

<a id="Import"></a>

## Import

MeshletGeometryUtils is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import * as MeshletGeometryUtils from 'three/addons/utils/MeshletGeometryUtils.js';
```

Utilities to process geometries into clusters (meshlets) of 64 triangles with a chain of simplified levels of detail, used by the meshlet drawing pipelines.

## Static Properties

<a id="MAX_LODS"></a>

### .MAX_LODS : number (constant)

The maximum number of levels of detail of a geometry.

<a id="MESHLET_SIZE"></a>

### .MESHLET_SIZE : number (constant)

The number of triangles of a meshlet. Meshlets are padded with degenerate triangles to this size.

<a id="ready"></a>

### .ready : Promise (constant)

Resolves when the meshoptimizer modules are ready to process geometries.

## Static Methods

<a id="createMeshlets"></a>

### .createMeshlets( geometry : BufferGeometry, group : Object ) : Object

Builds meshlets of 64 triangles and a chain of simplified levels of detail for the given geometry. Identical vertices are welded first and all levels index the same vertices. The vertex data is interleaved into one storage buffer and accessed through the returned functions.

**geometry**

The geometry, with position and normal attributes.

**group**

An optional material group whose triangles are processed independently.

Default is `null`.

**Returns:** The meshlet data.

<a id="Source"></a>

## Source

[examples/jsm/utils/MeshletGeometryUtils.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/utils/MeshletGeometryUtils.js)
