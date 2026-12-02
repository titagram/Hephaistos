> Three.js r187 · Addons / Lines · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Wireframe.html.md) · [API online](https://threejs.org/docs/pages/Wireframe.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="Wireframe"></a>

# Wireframe

A class for creating wireframes based on wide lines.

This module can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), import the class from `lines/webgpu/Wireframe.js`.

## Code Example

```js
const geometry = new THREE.IcosahedronGeometry();
const wireframeGeometry = new WireframeGeometry2( geo );
const wireframe = new Wireframe( wireframeGeometry, material );
scene.add( wireframe );
```

<a id="Import"></a>

## Import

Wireframe is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { Wireframe } from 'three/addons/lines/Wireframe.js';
```

<a id="Constructor"></a>

## Constructor

### new Wireframe( geometry : LineSegmentsGeometry, material : LineMaterial )

Constructs a new wireframe.

**geometry**

The line geometry.

**material**

The line material.

<a id="Properties"></a>

## Properties

<a id="isWireframe"></a>

### .isWireframe : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="computeLineDistances"></a>

### .computeLineDistances() : Wireframe

Computes an array of distance values which are necessary for rendering dashed lines. For each vertex in the geometry, the method calculates the cumulative length from the current point to the very beginning of the line.

**Returns:** A reference to this instance.

<a id="Source"></a>

## Source

[examples/jsm/lines/Wireframe.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lines/Wireframe.js)
