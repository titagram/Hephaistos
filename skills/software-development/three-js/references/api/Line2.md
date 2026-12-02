> Three.js r187 · Addons / Lines · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Line2.html.md) · [API online](https://threejs.org/docs/pages/Line2.html)

*Inheritance: EventDispatcher → Object3D → Mesh → LineSegments2 →*

<a id="Line2"></a>

# Line2

A polyline drawn between vertices.

This adds functionality beyond [Line](Line.md), like arbitrary line width and changing width to be in world units.It extends [LineSegments2](LineSegments2.md), simplifying constructing segments from a chain of points.

This module can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), import the class from `lines/webgpu/Line2.js`.

## Code Example

```js
const geometry = new LineGeometry();
geometry.setPositions( positions );
geometry.setColors( colors );
const material = new LineMaterial( { linewidth: 5, vertexColors: true } };
const line = new Line2( geometry, material );
scene.add( line );
```

<a id="Import"></a>

## Import

Line2 is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { Line2 } from 'three/addons/lines/Line2.js';
```

<a id="Constructor"></a>

## Constructor

### new Line2( geometry : LineGeometry, material : LineMaterial )

Constructs a new wide line.

**geometry**

The line geometry.

**material**

The line material.

<a id="Properties"></a>

## Properties

<a id="isLine2"></a>

### .isLine2 : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[examples/jsm/lines/Line2.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lines/Line2.js)
