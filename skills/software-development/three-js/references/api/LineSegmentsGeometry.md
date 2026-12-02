> Three.js r187 · Addons / Lines · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LineSegmentsGeometry.html.md) · [API online](https://threejs.org/docs/pages/LineSegmentsGeometry.html)

*Inheritance: InstancedBufferGeometry →*

<a id="LineSegmentsGeometry"></a>

# LineSegmentsGeometry

A series of vertex pairs, forming line segments.

This is used in [LineSegments2](LineSegments2.md) to describe the shape.

<a id="Import"></a>

## Import

LineSegmentsGeometry is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LineSegmentsGeometry } from 'three/addons/lines/LineSegmentsGeometry.js';
```

<a id="Constructor"></a>

## Constructor

### new LineSegmentsGeometry()

Constructs a new line segments geometry.

<a id="Properties"></a>

## Properties

<a id="isLineSegmentsGeometry"></a>

### .isLineSegmentsGeometry : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="applyMatrix4"></a>

### .applyMatrix4( matrix : Matrix4 ) : LineSegmentsGeometry

Applies the given 4x4 transformation matrix to the geometry.

**matrix**

The matrix to apply.

**Returns:** A reference to this instance.

<a id="fromEdgesGeometry"></a>

### .fromEdgesGeometry( geometry : EdgesGeometry ) : LineSegmentsGeometry

Setups this line segments geometry from the given edges geometry.

**geometry**

The geometry that should be used as a data source for this geometry.

**Returns:** A reference to this geometry.

<a id="fromLineSegments"></a>

### .fromLineSegments( lineSegments : LineSegments ) : LineSegmentsGeometry

Setups this line segments geometry from the given line segments.

**lineSegments**

The line segments that should be used as a data source for this geometry. Assumes the source geometry is not using indices.

**Returns:** A reference to this geometry.

<a id="fromMesh"></a>

### .fromMesh( mesh : Mesh ) : LineSegmentsGeometry

Setups this line segments geometry from the given mesh.

**mesh**

The mesh geometry that should be used as a data source for this geometry.

**Returns:** A reference to this geometry.

<a id="fromWireframeGeometry"></a>

### .fromWireframeGeometry( geometry : WireframeGeometry ) : LineSegmentsGeometry

Setups this line segments geometry from the given wireframe geometry.

**geometry**

The geometry that should be used as a data source for this geometry.

**Returns:** A reference to this geometry.

<a id="setColors"></a>

### .setColors( array : Float32Array | Array.<number> ) : LineSegmentsGeometry

Sets the given line colors for this geometry. The length must be a multiple of six since each line segment is defined by a start end color in the pattern `(rgb rgb)`.

**array**

The position data to set.

**Returns:** A reference to this geometry.

<a id="setPositions"></a>

### .setPositions( array : Float32Array | Array.<number> ) : LineSegmentsGeometry

Sets the given line positions for this geometry. The length must be a multiple of six since each line segment is defined by a start end vertex in the pattern `(xyz xyz)`.

**array**

The position data to set.

**Returns:** A reference to this geometry.

<a id="Source"></a>

## Source

[examples/jsm/lines/LineSegmentsGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lines/LineSegmentsGeometry.js)
