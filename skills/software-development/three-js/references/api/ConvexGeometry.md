> Three.js r187 · Addons / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ConvexGeometry.html.md) · [API online](https://threejs.org/docs/pages/ConvexGeometry.html)

*Inheritance: EventDispatcher → BufferGeometry →*

<a id="ConvexGeometry"></a>

# ConvexGeometry

This class can be used to generate a convex hull for a given array of 3D points. The average time complexity for this task is considered to be O(nlog(n)).

## Code Example

```js
const geometry = new ConvexGeometry( points );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00 } );
const mesh = new THREE.Mesh( geometry, material );
scene.add( mesh );
```

<a id="Import"></a>

## Import

ConvexGeometry is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ConvexGeometry } from 'three/addons/geometries/ConvexGeometry.js';
```

<a id="Constructor"></a>

## Constructor

### new ConvexGeometry( points : Array.<Vector3> )

Constructs a new convex geometry.

**points**

An array of points in 3D space which should be enclosed by the convex hull.

<a id="Source"></a>

## Source

[examples/jsm/geometries/ConvexGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/geometries/ConvexGeometry.js)
