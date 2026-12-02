> Three.js r187 · Addons / Lines · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LineSegments2.html.md) · [API online](https://threejs.org/docs/pages/LineSegments2.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="LineSegments2"></a>

# LineSegments2

A series of lines drawn between pairs of vertices.

This adds functionality beyond [LineSegments](LineSegments.md), like arbitrary line width and changing width to be in world units. [Line2](Line2.md) extends this object, forming a polyline instead of individual segments.

This module can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), import the class from `lines/webgpu/LineSegments2.js`.

## Code Example

```js
const geometry = new LineSegmentsGeometry();
geometry.setPositions( positions );
geometry.setColors( colors );
const material = new LineMaterial( { linewidth: 5, vertexColors: true } };
const lineSegments = new LineSegments2( geometry, material );
scene.add( lineSegments );
```

<a id="Import"></a>

## Import

LineSegments2 is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LineSegments2 } from 'three/addons/lines/LineSegments2.js';
```

<a id="Constructor"></a>

## Constructor

### new LineSegments2( geometry : LineSegmentsGeometry, material : LineMaterial )

Constructs a new wide line.

**geometry**

The line geometry.

**material**

The line material.

<a id="Properties"></a>

## Properties

<a id="isLineSegments2"></a>

### .isLineSegments2 : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="computeLineDistances"></a>

### .computeLineDistances() : LineSegments2

Computes an array of distance values which are necessary for rendering dashed lines. For each vertex in the geometry, the method calculates the cumulative length from the current point to the very beginning of the line.

**Returns:** A reference to this instance.

<a id="raycast"></a>

### .raycast( raycaster : Raycaster, intersects : Array.<Object> )

Computes intersection points between a casted ray and this instance.

**raycaster**

The raycaster.

**intersects**

The target array that holds the intersection points.

**Overrides:** [Mesh#raycast](Mesh.md#raycast)

<a id="Source"></a>

## Source

[examples/jsm/lines/LineSegments2.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lines/LineSegments2.js)
