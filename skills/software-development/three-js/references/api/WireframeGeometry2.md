> Three.js r187 · Addons / Lines · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WireframeGeometry2.html.md) · [API online](https://threejs.org/docs/pages/WireframeGeometry2.html)

*Inheritance: InstancedBufferGeometry → LineSegmentsGeometry →*

<a id="WireframeGeometry2"></a>

# WireframeGeometry2

A special type of line segments geometry intended for wireframe rendering.

This is used in [Wireframe](Wireframe.md) to describe the shape.

## Code Example

```js
const geometry = new THREE.IcosahedronGeometry();
const wireframeGeometry = new WireframeGeometry2( geo );
```

<a id="Import"></a>

## Import

WireframeGeometry2 is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { WireframeGeometry2 } from 'three/addons/lines/WireframeGeometry2.js';
```

<a id="Constructor"></a>

## Constructor

### new WireframeGeometry2( geometry : BufferGeometry )

Constructs a new wireframe geometry.

**geometry**

The geometry to render the wireframe for.

<a id="Properties"></a>

## Properties

<a id="isWireframeGeometry2"></a>

### .isWireframeGeometry2 : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[examples/jsm/lines/WireframeGeometry2.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lines/WireframeGeometry2.js)
