> Three.js r187 · Addons / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BoxLineGeometry.html.md) · [API online](https://threejs.org/docs/pages/BoxLineGeometry.html)

*Inheritance: EventDispatcher → BufferGeometry →*

<a id="BoxLineGeometry"></a>

# BoxLineGeometry

A special type of box geometry intended for [LineSegments](LineSegments.md).

## Code Example

```js
const geometry = new BoxLineGeometry();
const material = new THREE.LineBasicMaterial( { color: 0x00ff00 } );
const lines = new THREE.LineSegments( geometry, material );
scene.add( lines );
```

<a id="Import"></a>

## Import

BoxLineGeometry is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { BoxLineGeometry } from 'three/addons/geometries/BoxLineGeometry.js';
```

<a id="Constructor"></a>

## Constructor

### new BoxLineGeometry( width : number, height : number, depth : number, widthSegments : number, heightSegments : number, depthSegments : number )

Constructs a new box line geometry.

**width**

The width. That is, the length of the edges parallel to the X axis.

Default is `1`.

**height**

The height. That is, the length of the edges parallel to the Y axis.

Default is `1`.

**depth**

The depth. That is, the length of the edges parallel to the Z axis.

Default is `1`.

**widthSegments**

Number of segmented rectangular sections along the width of the sides.

Default is `1`.

**heightSegments**

Number of segmented rectangular sections along the height of the sides.

Default is `1`.

**depthSegments**

Number of segmented rectangular sections along the depth of the sides.

Default is `1`.

<a id="Source"></a>

## Source

[examples/jsm/geometries/BoxLineGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/geometries/BoxLineGeometry.js)
