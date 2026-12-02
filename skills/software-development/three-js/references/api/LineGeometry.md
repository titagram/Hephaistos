> Three.js r187 · Addons / Lines · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LineGeometry.html.md) · [API online](https://threejs.org/docs/pages/LineGeometry.html)

*Inheritance: InstancedBufferGeometry → LineSegmentsGeometry →*

<a id="LineGeometry"></a>

# LineGeometry

A chain of vertices, forming a polyline.

This is used in [Line2](Line2.md) to describe the shape.

## Code Example

```js
const points = [
	new THREE.Vector3( - 10, 0, 0 ),
	new THREE.Vector3( 0, 5, 0 ),
	new THREE.Vector3( 10, 0, 0 ),
];
const geometry = new LineGeometry();
geometry.setFromPoints( points );
```

<a id="Import"></a>

## Import

LineGeometry is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LineLineGeometry2 } from 'three/addons/lines/LineGeometry.js';
```

<a id="Constructor"></a>

## Constructor

### new LineGeometry()

Constructs a new line geometry.

<a id="Properties"></a>

## Properties

<a id="isLineGeometry"></a>

### .isLineGeometry : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="fromLine"></a>

### .fromLine( line : Line ) : LineGeometry

Setups this line segments geometry from the given line.

**line**

The line that should be used as a data source for this geometry.

**Returns:** A reference to this geometry.

<a id="setColors"></a>

### .setColors( array : Float32Array | Array.<number> ) : LineGeometry

Sets the given line colors for this geometry.

**array**

The position data to set.

**Overrides:** [LineSegmentsGeometry#setColors](LineSegmentsGeometry.md#setColors)

**Returns:** A reference to this geometry.

<a id="setFromPoints"></a>

### .setFromPoints( points : Array.<(Vector3|Vector2)> ) : LineGeometry

Setups this line segments geometry from the given sequence of points.

**points**

An array of points in 2D or 3D space.

**Returns:** A reference to this geometry.

<a id="setPositions"></a>

### .setPositions( array : Float32Array | Array.<number> ) : LineGeometry

Sets the given line positions for this geometry.

**array**

The position data to set.

**Overrides:** [LineSegmentsGeometry#setPositions](LineSegmentsGeometry.md#setPositions)

**Returns:** A reference to this geometry.

<a id="Source"></a>

## Source

[examples/jsm/lines/LineGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lines/LineGeometry.js)
